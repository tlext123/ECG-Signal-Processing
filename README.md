# ECG-Signal-Processing
This repo documents my project on ECG signal processing. The aim of this project is to explore signal processing in a medical context. 
This project aims to explore ECG signal classification using deep learning, synthetic noise will be added to the ECG data in an attempt
to simulate real-world conditions for wearable devices.

## Overview
Wearable devices increasingly rely on ECG signal monitoring to detect cardiac abnormalities, however, these signals are often 
contaminated by noise sources such as motion artifacts, electrode interference, and baseline wander.

This project explores:
- Signal processing and augmentation techniques for ECG signals.
- The effect of synthetic noise on classification accuracy.
- Deep learning architectures for robust arrhythmia classification.

## Dataset
This project use the MIT-BIH Arrhythmia Database (https://physionet.org/content/mitdb/1.0.0/) from PhysioNet.

- 48 half-hour two-channel ECG recordings (MLII and V5)
- Sampling frequency: 360 Hz
- Annotations: Normal, ventricular, supraventricular, fusion, and unclassified beats

## Methodology
1. **Data Loading & Visualization** – Read `.dat` and `.atr` files using `wfdb`.
2. **Preprocessing** – Bandpass filtering, baseline wander removal, and normalization.
3. **Signal Augmentation** – Synthetic noise simulation (motion, baseline drift, electrode interference).
4. **Feature Extraction** – Frequency-domain analysis using FFT and Welch’s method.
5. **Modeling** – CNN and LSTM architectures for arrhythmia classification.
6. **Evaluation** – Model robustness under different noise levels.
