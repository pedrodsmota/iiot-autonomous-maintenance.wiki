There are three levels, from a few minutes to a few hours. Pick the one you need.

| Level | You get | Needs | Time |
|---|---|---|---|
| A. Look at the results | The main figures and tables, from the stored outputs | The repository only (no dataset, no GPU) | Minutes |
| B. From the features | Labels, models, metrics, baselines, thresholds | `features.zip` from the dataset | About 1.5 h without step 6 (tuning), which is the longest |
| C. From the raw signals | Everything, including preprocessing and features | The raw recordings and about 36 GB of free disk | Add steps 1-2 to level B |

## Setup

```bash
git clone https://github.com/pedrodsmota/iiot-autonomous-maintenance.git
cd iiot-autonomous-maintenance
python -m venv .venv && source .venv/bin/activate
pip install -r environment/requirements.txt
```

The results in the repository were produced with Python 3.9.6 on macOS (Apple MPS); the versions are in the header of [`environment/requirements.txt`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/environment/requirements.txt). A CUDA GPU or the CPU also work, with slightly different numbers (see below).

## A. Look at the results

```bash
jupyter lab notebooks/02_results.ipynb
```

The notebook reads `results/` and rebuilds the main tables and figures of the evaluation. Its last section, optional, loads a trained model (needs PyTorch).

## B. From the features

1. Download `features.zip` from [Zenodo](https://doi.org/10.5281/zenodo.23900128) and unzip it into `data/`, so that you have `data/features/<sensor>_features.csv`.
2. Run steps 3 to 11:

```bash
cd prognostics
python 03_pca_features.py            # PCA (used only to build the labels)
python 04_construct_health_labels.py # GMM health stages -> Health Index labels
python 05_build_dataset.py           # block split, scaler, contiguous sequences
python 06_tune_hyperparameters.py    # Optuna: the longest step, optional
python 07_train_final_model.py       # final models + test metrics (~10 min)
python 08_evaluate_baselines.py      # random forest, ridge, amplitude regression
python 09_loso_eval.py piezo         # whole sessions held out (~20 min per sensor; also adxl, mpu)
python 10_choose_thresholds.py       # target RUL = time to act + error margin
python 11_loso_decision_zone_error.py
```

To skip step 6, keep the hyperparameters that are already in `models/`. To keep the data outside the repository, set `IIOT_DATA_DIR=/path/to/data`.

## C. From the raw signals

Download the whole dataset ([`data/README.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/data/README.md)) and run everything, steps 1 to 11, with `bash prognostics/run_all.sh`. Step 1 writes about 36 GB of CSV to `data/synchronized/`.

## What you should get

Test metrics (`results/metrics.json`):

| Sensor | HI RMSE | HI MAE | RUL MAE after the FPT |
|---|---|---|---|
| ADXL345 | 0.0492 | 0.0292 | 0.49 h |
| Piezoelectric | 0.0412 | 0.0294 | 0.57 h |
| MPU9250 | 0.0840 | 0.0472 | 0.93 h |

- **Small differences are normal.** Seeds are fixed, but CPU, CUDA, and Apple MPS give slightly different weights.
- **Checked from a clean clone**, with the versions in `requirements.txt`: steps 3-5, 7, 8, 10, and 11, and step 9 for the piezoelectric sensor, gave the same numbers as those in `results/`.
- **These test errors are optimistic.** The test blocks come from the same life cycle as the training blocks. Holding out whole sessions (step 9) gives errors 2-3 times higher. Use those when you compare with other work.

## Check the online pipeline without hardware

The scripts that run on the edge nodes reproduce the training preprocessing. You can replay a recording and compare the features window by window:

```bash
python dataset/parquet_to_csv.py --src data/raw/ARM2_piezo --dst data/raw_csv/ARM2_piezo   # replay modes read CSV
cd online
python online_rul_piezo.py --csv ../data/raw_csv/ARM2_piezo/trial_15.csv \
    --model ../models/model_piezo.pt --scaler ../models/scaler_piezo.pkl \
    --dump-features /tmp/dump.csv
python check_online_features.py /tmp/dump.csv ../data/features/piezo_features.csv trial_15.csv
```

The median relative difference should be at float precision (about 1e-7 to 1e-8).

**Details:** [`prognostics/README.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/prognostics/README.md) (what each step reads and writes, design choices) · [`models/README.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/models/README.md) (loading a model) · [`results/README.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/results/README.md) · [`online/README.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/online/README.md).
