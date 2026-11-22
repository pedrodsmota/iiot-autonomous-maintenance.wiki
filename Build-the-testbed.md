This page puts the installation in order. Each step links to the README with the full instructions.

![Devices of the testbed and their connections](https://raw.githubusercontent.com/pedrodsmota/iiot-autonomous-maintenance/main/docs/figures/testbed_devices.png)

## What you need

- 3 x [EEZYbotARM Mk2](https://www.instructables.com/EEZYbotARM-Mk2-3D-Printed-Robot/) arms in PLA, with the ["Parallel Gripper for EEZYbotARM MK2" by sthone](https://www.thingiverse.com/thing:4362304) and a PCA9685 servo driver HAT on each control device.
- 9 x Raspberry Pi 3 Model B and 1 x Raspberry Pi Pico W.
- Sensors: ADXL345 (Arm #1), DFRobot DFR0052 piezoelectric (Arm #2), MPU9250 (Arm #3).
- A 3D printer driven by OctoPrint (on the testbed: Creality Ender-3 S1 Pro, 0.6 mm nozzle, PLA).
- A computer with the Eclipse 4diac IDE **1.11.0**.

| Asset | Devices |
|---|---|
| Each arm | A control device (servos) and a PdM node (estimation and decision). Arms #1 and #3 also have a sampling device; on Arm #2, the Pico W samples the piezoelectric sensor |
| Printer | An AdM node: OctoPrint + DINASORE |

The high-rate streams use Ethernet (sampling device -> PdM node, Arms #1 and #3) or USB serial (Pico W -> PdM node, Arm #2). Everything else uses Wi-Fi.

## Installation order

**1. DINASORE on every Raspberry Pi, in the right version.** This is the most common mistake. The control devices, the sampling devices, and the AdM node need tag `v0.1`, because `CONNECT_MQTT` and `READ_MQTT` do not receive messages with later versions. The PdM nodes ran `master` (`d428b74`), but they only publish, so `v0.1` works there too. [Why](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/iec61499/README.md#dinasore-versions)

```bash
git clone https://github.com/DIGI2-FEUP/dinasore.git
git -C dinasore checkout v0.1
```

**2. A Mosquitto broker on every node that receives messages.** Mosquitto 2.0 and later only accept local connections by default and need a two-line configuration. [Mosquitto](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/iec61499/README.md#mosquitto)

**3. The function blocks.** On each device, copy the `.fbt` and `.py` files of the blocks it uses from [`iec61499/IIOT_AM/function_blocks/`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/tree/main/iec61499/IIOT_AM/function_blocks) to `dinasore/resources/function_blocks/`.

**4. Device by device:**

| Device | Additionally |
|---|---|
| Control devices | Enable I2C, install `adafruit-circuitpython-servokit`, copy `arm_config/` (the movements of the arms) |
| Sampling devices | Wire the sensor to SPI0, enable SPI, install `pigpio` (ADXL345) and `mosquitto-clients`, and build the sampling utility in the `dinasore` folder. `IMU_STREAM` runs it with `sudo` ([`acquisition/`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/tree/main/acquisition)) |
| Pico W | Copy `piezo_pico/main_online.py` to the board as `main.py`; analog output of the sensor to GP26 |
| PdM nodes | Install `mosquitto-clients` and `pv`. Create a separate virtual environment for the estimation, in the `dinasore` folder ([`requirements-pdm-online.txt`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/environment/requirements-pdm-online.txt)). Copy the online script of the sensor, `online_common.py`, and the model and scaler of the sensor to the folder of the function blocks ([`online/`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/tree/main/online)) |
| AdM node | OctoPi (OctoPrint) plus DINASORE `v0.1`. `export API_KEY=<your OctoPrint API key>` before starting DINASORE. Upload [`gripper.gcode`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/iec61499/replacement_part/gripper.gcode) to OctoPrint |

**5. Open the system in the 4diac IDE.** Use **File > Import > General > Existing Projects into Workspace** on `iec61499/IIOT_AM`, with *Copy projects into workspace* ticked and a workspace outside the repository. Do not use *System Import*. [Steps](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/iec61499/README.md#opening-the-system-in-the-4diac-ide)

**6. Adapt `IIOT_AM.sys` to your network.** The addresses are those of the laboratory (`10.227.x.x`, and `10.0.0.1` for the Ethernet streams). Change the `MGR_ID` of each device and the broker addresses in the applications.

**7. Start and deploy.** On each device, from the `dinasore` folder: `python core/main.py -a <device-ip> -p 61499`. Then deploy the applications from the IDE.

## If you change the printer or the part

The thresholds of the prescriptive rule (4.47 / 3.93 / 4.63 h of RUL for Arms #1 / #2 / #3) assume a time to act of 3.6 h: the print (3 h 26 min, measured) plus about 10 minutes to replace the gripper. With another printer, slice the [gripper](https://www.thingiverse.com/thing:4362304) again, measure the print, update `T_NEEDED_H` in [`prognostics/10_choose_thresholds.py`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/prognostics/10_choose_thresholds.py), run it, and set the new values in the `THRESHOLD` parameter of `RUL_THRESHOLD`.

The G-code is CC BY-NC (non-commercial use only), the license of the gripper it was sliced from.

## Validate

[`validation/`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/tree/main/validation) has the tests of the dissertation: one hour of operation (production cycles, MQTT round trip, continuity of the streams), the round-trip latency of the print order, and the end-to-end response time.

**Details:** [`iec61499/README.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/iec61499/README.md) (function blocks, MQTT topics, deployment) · [`docs/testbed.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/docs/testbed.md) · [`docs/architecture.md`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/main/docs/architecture.md) · [`environment/`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/tree/main/environment).
