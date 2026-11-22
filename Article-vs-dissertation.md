The repository has two versions of the code. They come from different models and trials, so their results are not interchangeable: use and cite the version that matches your source.

| Version | Source | Where |
|---|---|---|
| `v2.0-dissertation` | MSc dissertation, FEUP, 2026 ([hdl.handle.net/10216/177740](https://hdl.handle.net/10216/177740)) | Branch [`main`](https://github.com/pedrodsmota/iiot-autonomous-maintenance): latest version, start here |
| `v1.0-article` | P. Mota and R. Pinto, *Applied Sciences* 16(21), 10974, 2026 ([10.3390/app162110974](https://doi.org/10.3390/app162110974)) | Branch [`article`](https://github.com/pedrodsmota/iiot-autonomous-maintenance/tree/article): kept as a record, as it ran |

The two branches have separate histories on purpose: they are not meant to be merged. If GitHub offers a *Compare & pull request* between them, ignore it.

## What changed

| | Article | Dissertation |
|---|---|---|
| Models | CNN-BiLSTM, HI RMSE 0.0334 / 0.0426 / 0.0644 | Retrained, HI RMSE 0.0492 / 0.0412 / 0.0840 |
| Evaluation | Random blocks; about 80% of the test sequences span two non-adjacent blocks | One contiguous sequence per test block, plus whole sessions held out |
| Prescriptive rule | Threshold on the HI (`HI_THRESHOLD`: 0.4 / 0.3 / 0.3) | Threshold on the RUL (`RUL_THRESHOLD`: 4.47 / 3.93 / 4.63 h) |
| End-to-end trials | Margin of 2 to 8 min before the complete failure | Margin of 57 to 73 min |
| Response time | Measured locally on the AdM node, 258 to 336 ms | From the publication on the PdM node to printing, 207 to 215 ms |

Values for the ADXL345 / piezoelectric / MPU9250 arms.

## Correction to the article

The article states that faults were introduced before each of sessions 16-21. They were introduced in **five stages, in sessions 17-21**, as in the data card and in `metadata/sessions.csv`. The dataset files are correct.

## Not preserved from the article version

- The 4diac system file (`.sys`); the function blocks and screenshots of the applications are on the `article` branch.
- The scripts of the baseline rows of Table 4, of the figures, and of the print order test (the procedures are described in the READMEs of the branch).
- The dataset files built for the article (`*_dataset.pkl`, about 1.25 GB); the recordings are the same, on [Zenodo](https://doi.org/10.5281/zenodo.23900128).

**Details:** [README of the `article` branch](https://github.com/pedrodsmota/iiot-autonomous-maintenance/blob/article/README.md).
