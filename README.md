# PulseScope
### From Biomedical Signal Analysis to a Real-Time PPG Monitoring Device

PulseScope is an ongoing biomedical engineering project focused on understanding, processing and eventually acquiring photoplethysmography (PPG) signals using Python and embedded hardware.

The project begins with the analysis of an existing biomedical dataset and will progressively develop into a system capable of acquiring and processing PPG signals from a physical sensor connected to an ESP32.

## Objectives

- Explore photoplethysmography (PPG), ECG and respiration signals.
- Understand physiological time-series data and signal quality.
- Visualise and analyse biomedical signals using Python.
- Apply digital signal-processing techniques to PPG waveforms.
- Develop algorithms for pulse detection and heart-rate estimation.
- Acquire real-time PPG signals using an embedded hardware system.
- Process and evaluate signals collected from our own device.

## Technologies

**Software**
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

**Future Hardware**
- ESP32
- PPG sensor
- Embedded C/C++

## Dataset

**BIDMC PPG and Respiration Dataset**

Source: https://physionet.org/content/bidmc/1.0.0/

The dataset contains physiological recordings, including PPG, ECG, respiration and associated numerical measurements.

The original dataset is not included in this repository. Please obtain it from PhysioNet and follow its licensing and attribution requirements.

## Development Roadmap

### Stage 1 — Exploratory Data Analysis
- [x] Dataset acquisition and setup
- [x] Explore PPG, ECG and respiration signals
- [x] Analyse physiological measurements

### Stage 2 — Digital Signal Processing
- [ ] PPG noise investigation
- [ ] Digital filtering
- [ ] Pulse peak detection
- [ ] Inter-beat interval calculation

### Stage 3 — Algorithm Development
- [ ] Heart-rate estimation
- [ ] Comparison with reference measurements
- [ ] Signal-quality assessment

### Stage 4 — Hardware Development
- [ ] ESP32 and PPG sensor integration
- [ ] Real-time signal acquisition
- [ ] Collection of our own PPG recordings

### Stage 5 — System Integration
- [ ] Apply the Python processing pipeline to our own sensor data
- [ ] Real-time heart-rate estimation
- [ ] Evaluate system performance

## Repository Structure

- `notebooks/` — Data exploration and analysis.
- `src/` — Reusable signal-processing code.
- `outputs/figures/` — Generated visualisations.
- `docs/` — Project documentation and development notes.

## Disclaimer

This project is for educational and engineering research purposes. It is not intended for medical diagnosis or clinical decision-making.

## References

Pimentel et al., "Towards a Robust Estimation of Respiratory Rate from Pulse Oximeters," IEEE Transactions on Biomedical Engineering, 2016.

Dataset: https://physionet.org/content/bidmc/1.0.0/
