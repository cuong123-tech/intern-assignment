# M1: Sitting vs Falling — Binary Training Guide

**Model ID:** M1  
**Task:** Binary classification — `sitting` (0) vs `falling` 
## 1. Overview 
**Architecture:** `CTRGCN_RK3588`  
**Scripts:** `ctrgcn/rk3588/binary/train.py`, `ctrgcn/rk3588/binary/trainer.py`  
**Default config:** `ctrgcn/rk3588/binary/configs/m1_sitting_falling.json`  
**Last Updated:** June 8, 2026


## 2. Data strategy

### 2.1 Sources on NAS

```
gn-care/dataset/processed/
├── v1/           # online videos (782 folders)
├── test/         # lab / simulated videos (1023 folders)
└── fallvision/   # external benchmark — NOT used in baseline train
```

### 2.2 What we use for M1 baseline

| Source | Role | Reason |
|--------|------|--------|
| **v1 + test** | Development pool | Real deployment domain (online + lab); transition videos (e.g. sitting→fall) |
| **fallvision** | **Held-out external eval** | Different distribution (single-action clips); adding it to train would dominate ~61% of windows and skew the baseline |

**Do not physically merge folders on NAS.** `dataset.py` merges logically at load time via `MergedSkeletonDataset` + `--unified_split`.

### 2.3 Estimated windows (seq=30)

| Pool | Windows | sitting | falling |
|------|---------|---------|---------|
| v1 + test | ~158,262 | ~28,464 | ~129,798 |
| After 70/20/10 split | train ~110k / val ~32k / test ~16k | | |
| fallvision (eval only) | ~243,363 | ~82,283 | ~161,080 |

**Imbalance:** falling ≈ **4.6×** sitting in v1+test. Documented; baseline uses plain `CrossEntropyLoss` per team benchmark-first policy. Phase 2: `--use_class_weights` or `--loss_fn focal`.

### 2.4 Split method

```
v1 (prefix a_<video>) + test (prefix b_<video>)
        ↓
three_way_stratified_group_split(seed=42)
        ↓
train 70% | val 20% | test 10%
```

**Why group split by video?**  
Most clips contain **multiple actions** (transition). Splitting by frame would leak adjacent windows from the same video into train and test. Group split keeps entire videos in one partition.

**Why stratified?**  
Keeps ~50% falling / ~50% sitting **at the video-group level** in each split, so val/test are not empty of the minority class.

**Why seed=42?**  
Fixed in config for reproducibility across GPU machines. Change only intentionally and document in `TRAINING_RUN.md`.

### 2.5 How data is filtered and processed

Implemented in `ctrgcn/rk3588/dataset.py` → `COCOSkeletonDataset`:

1. **Class filter:** Only annotations whose category name matches `sitting` or `falling` regex patterns are kept. Standing, walking, bending, etc. are **skipped**.
2. **Windowing:** Sliding window of `sequence_length=30` frames per video sequence.
3. **Label:** Label of the **last frame** in the window (matches fall-detection latency design — decision reflects most recent pose).
4. **Normalization:** Keypoints centered and scaled by person bounding box; clip to `[-5, 5]`; z-channel padded with 0.
5. **Tensor shape:** `(C, T, V) = (3, 30, 17)` per sample.

**Reasoning:** Same preprocessing as RK3588 deploy (`detector_deploy.py`) so train/deploy parity is preserved.

---

## 3. Model config

### 3.1 Architecture

```python
CTRGCN_RK3588(
    num_classes=2,
    num_joints=17,
    in_channels=3,
    base_channel=16,
    adaptive=True,
    drop_out=0.5,
)
```

| Parameter | Value | Reason |
|-----------|-------|--------|
| `num_classes=2` | sitting / falling | Binary head only |
| `base_channel=16` | RK3588 default | Matches NPU deploy constraints (~25K params) |
| `sequence_length=30` | 30 frames | Same as deploy buffer and Run 13 reference |
| No softmax in model | Logits output | `CrossEntropyLoss` + RKNN export expect raw logits |

### 3.2 Class mapping (critical)

```json
{"sitting": 0, "falling": 1}
```

**Do not use** the `dataset.py` default for `num_classes=2` (`standing: 0, falling: 1`). M1 overrides via config / `--model_id M1`.

Fall class index **1** is used by `BinaryFallTrainer` for `val_fall_recall` / `test_fall_recall`.

---

## 4. Training config (baseline)

File: `ctrgcn/rk3588/binary/configs/m1_sitting_falling.json`

| Parameter | Baseline | Reason |
|-----------|----------|--------|
| `loss_fn` | `cross_entropy` | Benchmark-first; isolate data/architecture before loss tuning |
| `use_class_weights` | `false` | Same — imbalance noted but not corrected in baseline |
| `scheduler_type` | `reduce_on_plateau` | Team default; reacts to val loss plateau |
| `optimizer` | `AdamW` | Team standard |
| `lr` | `1e-3` | Doc default for RK3588 |
| `batch_size` | `16` | Doc default; safe for GPU memory |
| `epochs` | `100` | Upper bound; early stopping usually cuts earlier |
| `early_stopping` | `true`, patience `10` | Prevents overfit on majority (fall) class |
| `val_split` / `test_split` | `0.2` / `0.1` | Standard 70/20/10 |
| `cuda_memory_fraction` | `0.45` | Team convention on shared GPU servers |

### Success criteria (from project docs)

| Metric | Acceptance |
|--------|------------|
| **Fall recall** | ≥ 85% (critical) |
| Precision | ≥ 85% |
| F1 (macro) | ≥ 85% |

For M1 also watch **sitting precision** (false fall when lounging).

---

## 5. Script design

### 5.1 `train.py` — orchestration

Responsibilities (kept separate from trainer on purpose):

| Responsibility | Why in `train.py` |
|----------------|-------------------|
| Parse CLI + load JSON config | Reproducible runs on remote GPU without editing code |
| Resolve `class_mapping` for M1 | Prevents wrong default standing/falling |
| Call `create_data_loaders(args)` | Reuses existing split logic; no duplicate merge script |
| Build model, dirs, logging | One entry point for operators |
| Save `run_config.json`, `class_mapping.json` | Audit trail required by team |
| Invoke trainer + evaluation + plots | Wires into `results_utils` / `plot_utils` |

**Run from GPU server** (after mounting NAS):

```bash
cd ctrgcn/rk3588/binary

python train.py --config configs/m1_sitting_falling.json \
  --train_data_dir /mnt/nas/gn-care/dataset/processed/v1 \
  --test_data_dir  /mnt/nas/gn-care/dataset/processed/test \
  --unified_split
```

**Test-only** (evaluate checkpoint):

```bash
python train.py --config configs/m1_sitting_falling.json --test_only \
  --model_path runs/M1_sitting_falling/baseline/checkpoints/best_model.pth \
  --train_data_dir ... --test_data_dir ... --unified_split
```

### 5.2 `trainer.py` — training loop

`BinaryFallTrainer` vs team `FallDetectionTrainer`:

| Feature | Design choice | Reason |
|---------|---------------|--------|
| Best checkpoint metric | **Val macro F1** | Consistent with team 6-class pipeline and Optuna objective |
| Extra metric | **`val_fall_recall`** | Safety-critical; logged and stored even when F1 drives checkpoint |
| Loss options | CE + optional Focal | Phase 2 without code rewrite |
| Class weights | Optional via `calculate_class_weights` | Phase 2 for 4.6:1 imbalance |
| AMP | Off by default (`--use_amp`) | Baseline simplicity; enable on CUDA if needed |
| Early stopping | Restores best weights | Avoid serving last epoch when val F1 peaked earlier |

**Why not optimize only fall recall for checkpoint?** High recall alone can collapse sitting precision (predict everything as fall). F1 balances both; fall recall is monitored separately.

### 5.3 Output artifacts

```
runs/M1_sitting_falling/baseline/
├── run_config.json              # Full resolved args
├── logs/training_YYYYMMDD.log
├── checkpoints/
│   ├── best_model.pth           # Best val F1
│   ├── latest_checkpoint.pth
│   ├── final_model.pth
│   ├── class_mapping.json
│   └── model_info.json
└── results/
    ├── training_history.png
    ├── confusion_matrix.png
    └── test_results.json
```

Copy `best_model.pth` + `class_mapping.json` for ONNX → RKNN conversion later.

---

## 6. What to document after each run

Copy `personal/docs/templates/TRAINING_RUN_TEMPLATE.md` → `personal/docs/training_runs/M1_baseline_<date>.md`.

Minimum:

1. Exact command + `run_config.json` path  
2. NAS paths used  
3. Internal test metrics (v1+test 10% holdout)  
4. Fall recall + sitting precision from confusion matrix  
5. (Optional) FallVision external eval — separate step  
6. Comparison vs 6-class Run 13 (78.7% fall recall)  

---

## 7. Phase 2 (only if baseline fails)

In order:

1. `--use_class_weights`  
2. `--loss_fn focal --focal_gamma 2.0`  
3. Optuna (separate script, not included yet)  
4. Consider adding FallVision to train with **sample weighting** (not plain merge)  

---

## 8. FallVision external eval (post-baseline)

FallVision uses `*_processed.json` format. `FallVisionDataset` is documented but not yet in `dataset.py`. Options:

- Implement `FallVisionDataset` + eval script, or  
- Convert FallVision → COCO folders (notebook `csv_to_json.ipynb` exists)  

Keep FallVision out of training until internal v1+test baseline is documented.

---

## 9. File map

| File | Purpose |
|------|---------|
| `binary/train.py` | Entry point, config, evaluation |
| `binary/trainer.py` | `BinaryFallTrainer`, `FocalLoss`, `EarlyStopping` |
| `binary/configs/m1_sitting_falling.json` | Baseline hyperparameters + paths |
| `ctrgcn_rk3588.py` | Model definition |
| `dataset.py` | Load, filter, merge, split |
| `utils/results_utils.py` | JSON reports |
| `utils/plot_utils.py` | Curves + confusion matrix |

---

## 10. Quick checklist before first run

- [ ] NAS mounted on GPU server  
- [ ] Paths in config JSON updated  
- [ ] PyTorch + sklearn + matplotlib installed  
- [ ] `class_mapping`: sitting=0, falling=1 verified in `checkpoints/class_mapping.json` after start  
- [ ] `run_config.json` saved under `save_dir`  
- [ ] Training log template prepared for post-run documentation  
