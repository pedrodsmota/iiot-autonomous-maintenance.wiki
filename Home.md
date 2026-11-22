**Predict a failure, decide when to act, and 3D-print the replacement part before the component breaks: without a human in the decision.**

This project closes the maintenance loop on a laboratory production line. Vibration sensors on the grippers of three robotic arms stream data to edge nodes. On each node, a CNN-BiLSTM model estimates the Health Index (HI) and the Remaining Useful Life (RUL) of the gripper. When the RUL falls below the time needed to print and install a new gripper, a print order is sent to a 3D printer. Everything runs as an IEC 61499 distributed control application (DINASORE) on Raspberry Pi devices, communicating over MQTT.

![System architecture](https://raw.githubusercontent.com/pedrodsmota/iiot-autonomous-maintenance/main/docs/figures/architecture.png)

## Choose your path

| I want to... | Start here |
|---|---|
| Use the run-to-failure dataset, with or without the code | [[Use the dataset]] |
| Check or rebuild the models and the results | [[Reproduce the results]] |
| Set up the system on my own hardware | [[Build the testbed]] |
| Fix something that does not work | [[Troubleshooting]] |
| Find the code of the article in *Applied Sciences* | [[Article vs dissertation]] |

## How this wiki relates to the repository

This wiki is a guide: it puts the documentation in the order in which you need it. The reference documentation lives in the READMEs of the [repository](https://github.com/pedrodsmota/iiot-autonomous-maintenance), versioned with the code, and each page here links to them. When the two disagree, the README is right.

The wiki describes the `main` branch (release `v2.0-dissertation`).

## Links

| | |
|---|---|
| Code | [github.com/pedrodsmota/iiot-autonomous-maintenance](https://github.com/pedrodsmota/iiot-autonomous-maintenance) |
| Dataset | Zenodo [10.5281/zenodo.23900128](https://doi.org/10.5281/zenodo.23900128) · [Kaggle](https://www.kaggle.com/datasets/pedrodesousamota/run-to-failure-vibration-of-3d-printed-grippers) |
| MSc dissertation (FEUP, 2026) | [hdl.handle.net/10216/177740](https://hdl.handle.net/10216/177740) |
| Article (*Applied Sciences*, 2026) | [10.3390/app162110974](https://doi.org/10.3390/app162110974) |

How to cite: see [the README](https://github.com/pedrodsmota/iiot-autonomous-maintenance#how-to-cite) or the *Cite this repository* button. Questions and problems: [open an issue](https://github.com/pedrodsmota/iiot-autonomous-maintenance/issues).
