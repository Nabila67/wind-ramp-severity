# wind-ramp-severity

Code and result tables for the paper **"A Leakage-Aware Transformer Framework for Wind Power Ramp Severity Classification and Operational Alert Evaluation"** (N. A. Khodeir, M. S. Eltohamy; Electronics Research Institute, Cairo, Egypt).

The study asks whether a Transformer can predict the **direction and severity of the next 15-minute wind power ramp** better than simple baselines once label leakage is removed. The task has eight classes (four Z-score severity levels × two directions). The model sees only a causal window of the eight preceding quarter-hours; the labels are built from capacity-normalised ramps and statistics fitted on 2015–2023 and then frozen.

## Main findings (2024 test year)

* In the Belgian total, offshore and Wallonia series the Transformer is statistically tied with persistence on macro-F1; in Flanders persistence is significantly better.
* The Transformer predicts a severe ramp as low far less often than persistence (0.2–2.4% against 21–26%).
* Predictions rest on the preceding ramp and the power level; hour, month and weekday are not used.
* As a severe-ramp alert the Transformer is not consistently better than persistence (see `results/*/*_table_alert_bootstrap.csv`).

Full numbers are in the paper and in `results/`.

## Repository contents

| Path | Content |
|---|---|
| `wind_ramp_severity.ipynb` | The complete pipeline (data loading, cleaning, labels, Transformer, baselines, bootstrap, attribution, alert evaluation, tables and figures) |
| `results/belgium/` | Tables and figures for the Belgian total (5 seeds) |
| `results/offshore/`, `results/flanders/`, `results/wallonia/` | Same outputs for the regional series (3 seeds) |
| `LICENSE` | MIT |

Each `results/<series>/` folder contains the CSV tables (baselines, seeds, bootstrap against persistence, ordinal metrics, alert rules, permutation importance, calendar ablation, class definitions, per-year distributions, frozen statistics, hyper-parameters) and the figures.

## Data

The data are the open Elia **wind power generation** data set (`ods031`, quarter-hourly measured and upscaled generation, day-ahead forecast and monitored capacity), 2015–2024:
<https://www.elia.be/en/grid-data/generation-data/wind-power-generation>

The raw data are not redistributed here. The notebook expects ten yearly Excel files `-2015.xlsx` … `-2024.xlsx` in one folder per series, each with the columns

`DateTime` (local time, `dd/mm/yyyy HH:MM`), `Measured & upscaled [MW]`, `Day-ahead forecast [MW]`, `Monitored Capacity [MW]`.

* **Belgian total:** the sum of the five Elia series (Federal offshore, two Flanders, two Wallonia) at each timestamp.
* **Offshore:** region Federal. **Flanders** and **Wallonia:** the sum of the series of that region.

Elia notes that, for 2018–2023, the measured-and-upscaled offshore series can differ from validated metering data by 100–300 MW per quarter-hour in about 10% of the time.

## How to run

1. Open `wind_ramp_severity.ipynb` in Google Colab with a GPU runtime (the paper used a Tesla T4).
2. Put the yearly files for one series on Google Drive and set `DATA_DIR`, `TAG` and `SEEDS` in the first code cell (instructions are in the second cell).
3. Run all cells. Trained models are checkpointed on Drive, so after a disconnect rerun from the top and finished seeds are reloaded.
4. Results are saved as `<TAG>_*.csv` and `<TAG>_fig_*.png` and zipped.

Settings used: window of 8 steps (2 h), horizon of one 15-minute step; train 2015–2022, validation 2023, test 2024; 2-layer Transformer encoder, 4 heads, d = 64, 567,496 parameters; Adam, learning rate 1e-3, batch 256, at most 30 epochs, early stopping on validation macro-F1 (patience 8); class-weighted cross-entropy; seeds 1, 42, 123, 7, 2024 (Belgian total) and 1, 42, 123 (regional series).

Data cleaning: stuck sensor values (more than 200 MW, repeated at least three times, isolated spikes) and any power above 105% of the installed capacity are set to missing; windows crossing a gap are skipped. (The Belgian total has no record above 105%, so the capacity rule does not affect it.)

## Software

Google Colab, Tesla T4 GPU, Python 3.13.16, PyTorch 2.14.1 (CUDA 13.0), NumPy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1, LightGBM 4.6.0, Matplotlib 3.10.0.

GPU training is not bit-wise reproducible: repeated runs agree to about the third decimal of macro-F1.

## Citation

If you use this code, please cite the paper (details to be added after publication) and the archived version of this repository (Zenodo DOI to be added).

## Licence

MIT, see `LICENSE`. The Elia data are subject to Elia's open-data terms.
