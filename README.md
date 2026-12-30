# Solar Vehicle Energy & Thermal Prediction

Hybrid physics-based machine learning for solar-powered race vehicles, developed as part of the Strategy subsystem at SolarMobil Manipal.

## Overview

This project investigates how physics-based models and lightweight machine learning can forecast vehicle energy consumption and component temperatures. It is an engineering simulation prototype intended to explore predictive models for future race-strategy and energy-management applications.

The two notebooks generate their own synthetic datasets. No measured vehicle telemetry is used, and the results are not evidence of real-vehicle performance.

## Notebooks

| Notebook | Purpose |
| --- | --- |
| [01_energy_prediction_model.ipynb](01_energy_prediction_model.ipynb) | Predict net battery energy per track segment and aggregate it over a lap. |
| [02_thermal_prediction_model.ipynb](02_thermal_prediction_model.ipynb) | Forecast motor, controller and battery temperatures and explore temperature-threshold warnings. |

## Methodology

### Energy prediction

- Simulate 50 runs over one 6 km track, divided into 20 segments of 300 m each (1,000 segment samples).
- Build a physics baseline accounting for aerodynamic drag, rolling resistance, gradient, acceleration, drivetrain losses, regeneration, auxiliary demand and solar input.
- Train Ridge Regression, XGBoost and MLP residual-correction models.
- Split entire runs into training, validation and test partitions (32/8/10).
- Select by validation RMSE, refit on training and validation runs, and evaluate held-out runs.
- Export the selected model and feature configuration using Joblib.

### Thermal prediction

- Simulate 50 thermal runs and fit first- and second-order thermal RC models.
- Estimate hidden thermal state using a causal Kalman filter.
- Compare persistence, RC baselines and Ridge, XGBoost and GRU residual corrections.
- Forecast motor, controller and battery temperatures at 30, 60 and 300 seconds.
- Use separate training, validation, uncertainty calibration and test runs (30/6/4/10).
- Evaluate temperature errors, empirical interval coverage and illustrative threshold-crossing warnings.
- Generate compact C inference code and ONNX and INT8 TensorFlow Lite residual-model exports; compare exported predictions against Python on the host.

## Results

The following saved notebook results are from synthetic data only.

| Energy metric (selected Physics + Ridge model) | Value |
| --- | ---: |
| Held-out runs | 10 |
| Segment MAE | 0.789 Wh/km |
| Segment RMSE | 1.007 Wh/km |
| Mean absolute lap error | 8.66% |
| Lap MAE | 3.855 Wh |

The thermal notebook selects RC2 + Ridge as the compact candidate for all three components. More complex candidates are also evaluated. The notebook reports per-horizon temperature errors, uncertainty coverage, warning false-alarm and miss rates, and host inference costs. Its saved host C/Python parity check reports a maximum difference of about 6.1e-7 °C; this is numerical implementation agreement, not thermal forecasting accuracy.

## Tech stack

Python · NumPy · Pandas · SciPy · scikit-learn · XGBoost · TensorFlow/Keras · Matplotlib · Joblib · ONNX · ONNX Runtime · TensorFlow Lite · C · Jupyter Notebook

## Getting started

Python 3.12 in a clean Linux/Colab environment is a suitable starting point for the pinned dependencies. Platform-specific packages may need adjustment on other systems.

```bash
git clone https://github.com/hanshikachoudhary2007/Solar-Vehicle-Energy-Thermal-Prediction.git
cd innovation_solarmobil
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
SOLARMOBIL_SKIP_INSTALL=1 python -m jupyter notebook
```

Open the energy or thermal notebook and run cells from top to bottom. Neither requires an external CSV download. Alternatively, run the notebooks in Google Colab using their existing installation cells. A C compiler is optional for the host C parity test.

## Repository structure

```text
Solar-Vehicle-Energy-Thermal-Prediction/
├── 01_energy_prediction_model.ipynb
├── 02_thermal_prediction_model.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

Running the notebooks generates local `energy_segment_artifacts/` and `thermal_artifacts/` directories with models, evaluation tables, plots and deployment experiments. These generated directories are not currently tracked in the repository.

## Limitations and future work

- Both experiments rely on synthetic data and configurable engineering assumptions, not calibrated vehicle telemetry.
- The energy test uses held-out runs on the same simulated track, not unseen tracks.
- The energy MLP training output contains a convergence warning.
- Thermal forecasts assume current loading conditions persist over the forecast horizon; uncertainty and event warnings are approximate.
- Vehicle parameters, component limits and sensor characteristics require real-world confirmation.
- The exported thermal inference code is a host-tested prototype. STM32 memory, latency, firmware integration, CAN acquisition, controller safety and track validation remain to be demonstrated.
- The repository does not include a complete driver advisory dashboard or race controller. Do not use these models as a substitute for validated vehicle protection systems.

## Author

Hanshika Choudhary — B.Tech Computer Science and Engineering, MIT Manipal  
Strategy Subsytem,SolarMobil Manipal

GitHub: [hanshikachoudhary2007](https://github.com/hanshikachoudhary2007)
