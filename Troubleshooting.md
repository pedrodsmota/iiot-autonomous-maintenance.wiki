Problems met while building and using the system, and their solutions. If yours is not here, [open an issue](https://github.com/pedrodsmota/iiot-autonomous-maintenance/issues).

## 4diac IDE and DINASORE

**Every function block shows "type not set", or every application appears twice.**
You used *File > Import > 4diac IDE > System Import*. In 4diac 1.11 it does not load the function blocks of the project. Use **File > Import > General > Existing Projects into Workspace** on `iec61499/IIOT_AM`, tick *Copy projects into workspace*, and choose a workspace outside the repository. [Steps](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/iec61499/README.md#opening-the-system-in-the-4diac-ide)

**`CONNECT_MQTT` / `READ_MQTT` connect but never output a message.**
The node runs DINASORE `v1.0` or later. Use tag `v0.1` on every node that receives MQTT messages (control devices, sampling devices, AdM node). [Why](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/iec61499/README.md#dinasore-versions)

**A standard block I want to add is missing from the project.**
The project contains only the types the system uses. Copy the block from the `Tool Library` project that the IDE creates in the workspace.

## MQTT

**Devices cannot connect to a broker on another Raspberry Pi.**
Mosquitto 2.0 and later only accept local connections by default. Create `/etc/mosquitto/conf.d/testbed.conf` with `listener 1883` and `allow_anonymous true`, and restart Mosquitto. Only do this on an isolated laboratory network.

**Nothing arrives, although the broker accepts connections.**
`IIOT_AM.sys` still has the addresses of the laboratory (`10.227.x.x`, and `10.0.0.1` for the Ethernet streams). Replace them with your own, in the `MGR_ID` of each device and in the broker addresses of the applications.

## Sensors and streams

**`IMU_STREAM` starts but no samples arrive.**
Check, on the sampling device: SPI is enabled (`raspi-config`); the utility was built in the `dinasore` folder and `EXEC_PATH` points to it (`./adxl345spi` or `./mpu9250`); the user can run `sudo` without a password; `pigpio` is installed (ADXL345); `mosquitto-clients` is installed.

**Piezoelectric values above 65535 (e.g. 544544).**
Two serial lines were merged into one. Discard them; the pipeline and the online script already do.

**The piezoelectric signal changes level at session 15.**
The sensor was replaced after session 14. Multiply sessions 15-22 by `piezo_calibration_factor` from `sessions.csv`. The factor does not equalize the quiet windows, so a step remains. [Data card, 3.1](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/dataset/README.md#31-piezoelectric-sensor-replaced-after-session-14)

**The ADXL345 is flat (near zero) for long periods.**
The sensor was disconnected during part of the collection. Discard windows with near-zero variance. [Data card, 3.3](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/dataset/README.md#33-missing-adxl345-data)

**The MPU9250 has spikes of up to +/-16 g, one sample long.**
Isolated impulses of unknown cause, in every session. A 3-point median filter removes them. [Data card, 3.6](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/dataset/README.md#36-isolated-impulses-in-the-mpu9250)

## Online estimation (PdM nodes)

**PyTorch cannot be installed next to DINASORE.**
DINASORE runs on an older Python than PyTorch requires. That is why `RUL_ESTIMATION` launches the estimation script in its own virtual environment (`ENV_PATH`, relative to the `dinasore` folder), created with `environment/requirements-pdm-online.txt`.

**`RUL_ESTIMATION` outputs nothing, or a RUL of -1.**
Check that `ENV_PATH`, `SCRIPT_PATH`, `MODEL_PATH`, and `SCALER_PATH` exist (the last three are relative to `dinasore/resources/function_blocks/`). The block logs every estimate to `dinasore/resources/logs/`. A RUL of -1 is normal during the warm-up: the model needs a sequence of 60 contiguous 1-s windows, so about one minute after the start, and again after windows without signal restart the sequence. `RUL_THRESHOLD` ignores negative values.

**I want to introduce a fault without stopping the estimation.**
Arms #1 and #3: stop the `IMU_STREAM` block. Arm #2: `touch /tmp/piezo_pause` (resume with `rm /tmp/piezo_pause`). The paused interval is removed from the time scale.

## 3D printer

**`PRINT_START` or `PRINT_CHECK` fail.**
They read the OctoPrint API key from the environment variable `API_KEY`: `export API_KEY=<key>` before starting DINASORE on the AdM node. Check also that `gripper.gcode` is uploaded to OctoPrint, with the same name as `FILE_PATH` and in `local` storage.

**To repeat the round-trip latency test, nothing is published on `/PRINT_ACK`.**
The final applications do not publish it. Connect `/PRINT` directly to `PRINT_START`, without `PRINT_QUEUE`, and publish on `/PRINT_ACK` once `PRINT_START` has requested the print. [Details](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/validation/README.md#trigger-of-the-replacement-part-trigger_test)

## Pipeline and data

**My metrics differ slightly from those in `results/`.**
Normal: CPU, CUDA, and Apple MPS give slightly different weights, even with fixed seeds.

**Step 1 fills the disk.**
It writes about 36 GB of CSV. Skip steps 1 and 2: unzip `features.zip` from the dataset into `data/` and start at step 3.

**`torch.load` fails with an error about `weights_only`.**
PyTorch 2.6 and later load only weights by default. The checkpoints also store the hyperparameters and the label definition: use `torch.load(path, map_location="cpu", weights_only=False)`, as in [`models/README.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/models/README.md). Only do this with files you trust.

**The replay mode of the online scripts does not read the dataset files.**
The replay modes read CSV. Convert a session first: `python dataset/parquet_to_csv.py --src <dataset>/raw/ARM2_piezo --dst <output folder>`.

**After the Kaggle download, the pipeline does not find the files.**
Kaggle may place them in a subfolder. Move its contents so that `data/raw/` and `data/metadata/` exist, or point `IIOT_DATA_DIR` at that folder.
