# ECG Arrhythmia Classification — 1D CNN (MIT-BIH)

1D CNN for AAMI 5-class beat classification (N/S/V/F, Q dropped) on the 
MIT-BIH Arrhythmia Database.

## Pipeline
1. Missing value handling (forward fill)
2. Denoising — Butterworth lowpass (50 Hz)
3. Baseline wander removal — Butterworth highpass (0.5 Hz)
4. Non-Local Means noise reduction
5. R-peak-centered windowing (100 before, 150 after → 250 samples)
6. Train/val/test split, then SMOTE on training set only (avoids leakage)
7. 1D CNN training + evaluation

## Dataset
[MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/) via PhysioNet/wfdb

# ECG Arrhythmia Classification — 1D CNN (MIT-BIH)

1D CNN for AAMI 5-class beat classification (N/S/V/F, Q dropped) on the 
MIT-BIH Arrhythmia Database.

## Pipeline
1. Missing value handling (forward fill)
2. Denoising — Butterworth lowpass (50 Hz)
3. Baseline wander removal — Butterworth highpass (0.5 Hz)
4. Non-Local Means noise reduction
5. R-peak-centered windowing (100 before, 150 after → 250 samples)
6. Train/val/test split, then SMOTE on training set only (avoids leakage)
7. 1D CNN training + evaluation

## Dataset
[MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/) via PhysioNet/wfdb
