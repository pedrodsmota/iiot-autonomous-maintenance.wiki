Three 3D-printed robotic grippers, each monitored by a different vibration sensor, were run from new to complete failure under accelerated degradation: 22 sessions of about one hour, 16 of them healthy, five with progressively introduced faults (sessions 17-21), and the complete failure (session 22).

| Arm | Sensor | Rate | Folder |
|---|---|---|---|
| #1 | ADXL345 accelerometer, +/-16 g | 3200 Hz | `raw/ARM1_adxl345/` |
| #2 | DFRobot DFR0052 piezoelectric sensor, read by a Pico W | ~2800 Hz, not uniform | `raw/ARM2_piezo/` |
| #3 | MPU9250 accelerometer, +/-16 g | 4000 Hz | `raw/ARM3_mpu9250/` |

The dataset also contains `metadata/sessions.csv` (one row per session) and the features used to train the models (`features/`, one row per 1-s window).

## 1. Download

| Where | What you get |
|---|---|
| [Zenodo](https://doi.org/10.5281/zenodo.23900128) (citable, 3.8 GB) | One zip per folder, so you can download one sensor only, plus `README.md` and `sessions.csv` |
| [Kaggle](https://www.kaggle.com/datasets/pedrodesousamota/run-to-failure-vibration-of-3d-printed-grippers) | The same files in folders, with previews; you can work on it in a Kaggle notebook |

Commands to download into the `data/` folder of the code: [`data/README.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/data/README.md).

The files are Parquet: `pd.read_parquet` (needs `pyarrow`), Polars, DuckDB, or R `arrow::read_parquet`. For CSV, use [`dataset/parquet_to_csv.py`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/dataset/parquet_to_csv.py).

## 2. Read this before using the data

The recordings are stored **as recorded**. These issues affect almost any analysis:

| Issue | What to do |
|---|---|
| The piezoelectric sensor was **replaced after session 14** | Multiply `Vibration_Val` of sessions 15-22 by `piezo_calibration_factor` from `sessions.csv`. The factor equalizes the overall amplitude, not the quiet windows: a model can still see the step at session 15 |
| Piezoelectric values above 65535 | Two serial lines merged into one value: discard them |
| The ADXL345 was disconnected for part of the collection | Session 8 has no usable signal and sessions 6, 7, 9, 10, 11, and 22 are partial (column `adxl345_windows_without_signal`). Discard windows with near-zero variance (the code uses <= 1e-6 g^2 after a 1 Hz high-pass filter) |
| Session 16 of the piezoelectric sensor is in two files | Concatenate `trial_16.parquet` and `trial_16_1.parquet`, in this order |
| Many isolated single-sample impulses in the MPU9250 | Cause unknown, unlikely to be vibration. A 3-point median filter removes them. The published features and models keep them |
| No failure labels | Only the protocol (healthy / fault stage / failure). The health labels of the code are a modeling choice and encode elapsed time as much as condition |

The details, with numbers, are in section 3 of the [data card](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/dataset/README.md#3-known-issues---read-before-using-the-data).

```python
import pandas as pd
sessions = pd.read_csv("metadata/sessions.csv").set_index("session")
df = pd.read_parquet("raw/ARM2_piezo/trial_18.parquet")
df = df[df["Vibration_Val"] <= 65535]
df["vibration"] = df["Vibration_Val"] * sessions.loc[18, "piezo_calibration_factor"]
```

## 3. First steps

- [`notebooks/01_explore_dataset.ipynb`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/notebooks/01_explore_dataset.ipynb) loads the data, applies the corrections above, compares a healthy gripper with a heavily degraded one, follows the vibration level over the whole life cycle, and builds a simple time-to-failure target.
- If you train models, **hold out whole sessions**, not random windows: windows of the same session are nearly identical. In the code, holding out whole sessions gives errors 2-3 times higher than the block split ([`prognostics/09_loso_eval.py`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/prognostics/09_loso_eval.py)).
- To start from features rather than raw signals, use `features/`: 11 features per 1-s window and channel, computed after resampling to 2800 Hz and a causal 1 Hz high-pass filter.

**Details:** [data card](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/dataset/README.md) (setup, protocol, file formats, all columns) · [`acquisition/`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/tree/main/acquisition) (how the data was sampled).
