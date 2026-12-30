# VibeCane

**Real-Time Multimodal Terrain Classification on ESP32-S3 Using Hybrid IMU & Acoustic Sensor Fusion**

VibeCane is a lightweight, edge-AI pipeline for a smart walking stick that listens to and feels the ground beneath every step. By fusing **15 Hz 6-axis IMU motion data** with **sound signals** and compiling a **DPNet-inspired Random Forest classifier into pure C**, VibeCane classifies walking surfaces directly on a resource-constrained **Seeed Studio ESP32-S3** microcontroller—no cloud or heavy neural network runtime required.

## Key Features

* **Low-Rate Multimodal Fusion:** Combines 6-axis accelerometer/gyroscope (`ax, ay, az, gx, gy, gz`) and acoustic (`sound`) streams sampled at just **15 Hz**.

* **Session-Aware Windowing:** Uses a sliding window (**2.0 s / 30 samples** with **50% overlap / 15-sample step**) processed *per recording session* to prevent data leakage.

* **DPNet-Inspired Hybrid Feature Engineering:** Enhances baseline time-domain statistics with microcontroller-friendly **MFCCs**, **spectral centroid**, and **acoustic energy** features extracted via `librosa`.

* **Pure-C Embedded Deployment:** Automatically exports the winning Random Forest model as nested `if-else` conditionals in a standalone C header (`best_model_data.h`) ready for ESP32-S3 firmware.

## Dataset Collection & Target Terrain Classes


https://github.com/user-attachments/assets/18a8b7af-820b-493c-824b-766a9f5674bc



The dataset was collected using a **quadripod walking stick** (as shown in the attached video) equipped with a **Seeed Studio XIAO ESP32-S3** and manually labeled across 5 original classes (`corridor`, `lab`, `concrete`, `ramp_up`, `ramp_down`).

It contains **24,735 raw rows**. With `merge_ramps = True`, ramp directions are combined into 4 target classes:

| Class ID | Label | Description / Raw Samples | 
| ----- | ----- | ----- | 
| `0` | `concrete` | Outdoor / rough concrete surface (`5,490` samples) | 
| `1` | `corridor` | Smooth indoor hallway (`8,043` samples) | 
| `2` | `lab` | Indoor laboratory floor (`5,587` samples) | 
| `3` | `ramp` | Combined `ramp_up` (`2,791`) + `ramp_down` (`2,824`) = `5,615` samples | 

> **Total Segmented Windows:** `1,624` windows (stratified 70/30 train/test split -> `488` test windows).

## Signal Processing & Model Comparison

### 1. Baseline Model (28 Features)

For each of the 7 signals (`ax`, `ay`, `az`, `gx`, `gy`, `gz`, `sound`):

* Time-domain: **Mean**, **Standard Deviation**, **RMS**

* Frequency proxy: **Mean Absolute Difference (MAD)**

### 2. DPNet-Inspired Hybrid Model (42 Features)

* Retains the 24 IMU statistical features.

* Replaces raw sound stats with **8 MFCCs** (mean & std of each coefficient), **Spectral Centroid**, and **Total Sound Energy** adapted for 15 Hz acoustic/vibrational data.

### Performance Summary (`RandomForestClassifier`: `n_estimators=15`, `max_depth=6`)

| Metric | Baseline (28 features) | DPNet-Inspired Hybrid (42 features) | 
| ----- | ----- | ----- | 
| **Overall Accuracy** | `76.64%` | **`80.12%`** (+3.48%) | 
| `concrete` F1-score | `0.60` | **`0.68`** | 
| `corridor` F1-score | `0.84` | **`0.87`** | 
| `lab` F1-score | `0.82` | **`0.85`** | 
| `ramp` F1-score | `0.75` | **`0.77`** | 
| **Macro Avg F1** | `0.75` | **`0.79`** | 
| **Weighted Avg F1** | `0.76` | **`0.80`** | 

The notebook automatically compares both models and exports the superior **DPNet-inspired model** to `best_model_data.h`.

## Repository Structure

```
.
├── SoundML.ipynb          # End-to-end training, evaluation, and C exporter notebook
├── best_model_data.h      # Generated pure-C Random Forest header for ESP32-S3
└── README.md              # Project documentation

```

## Getting Started

### Prerequisites

* Python 3.9+ (or Google Colab)

* Required libraries:

  ```
  pip install numpy pandas matplotlib seaborn scikit-learn librosa
  
  ```

### Running the Pipeline

1. Open `SoundML.ipynb` in Jupyter or Google Colab.

2. Update `CONFIG['dataset_path']` in Section 1 to point to your CSV dataset containing:
   `['timestamp_iso', 'timestamp_ms', 'session_id', 'label', 'ax', 'ay', 'az', 'gx', 'gy', 'gz', 'sound']`

3. Toggle `CONFIG['merge_ramps'] = False` if you want to classify `ramp_up` and `ramp_down` separately.

4. Run all cells to train both models, inspect the confusion matrix & classification reports, and download `best_model_data.h`.

## Deploying on Seeed Studio ESP32-S3

The exporter generates a dependency-free header file with `#define` indices for all features and a single inference entry point:

```
#include "best_model_data.h"

// Populate float array matching the FEAT_* indices in best_model_data.h
float features[NUM_FEATURES];

// Returns class ID: 0 = concrete, 1 = corridor, 2 = lab, 3 = ramp
int predicted_class = predict_terrain(features);

```

## Configuration Reference

| Parameter | Default | Description | 
| ----- | ----- | ----- | 
| `merge_ramps` | `True` | Merges `ramp_up` and `ramp_down` into a single `ramp` class | 
| `sampling_rate_hz` | `15` | Sensor streaming frequency in Hz | 
| `window_size_sec` | `2.0` | Sliding window duration (`30` samples) | 
| `overlap_ratio` | `0.5` | Window overlap (`15`-sample step size) | 
| `random_state` | `42` | Seed for reproducible splits and forest training | 

## Future Improvements

* Separate `ramp_up` vs. `ramp_down` classification (`merge_ramps = False`).

* Add live ESP32-S3 C/C++ feature extraction examples (MFCC + RMS/MAD on-device).

* Expand dataset to additional surfaces (tactile paving, gravel, stairs, grass).

* Evaluate tree-depth vs. flash-memory footprint on the ESP32-S3.
