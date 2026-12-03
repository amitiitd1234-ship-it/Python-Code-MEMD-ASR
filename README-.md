# EEG Artifact Removal with MEMD–ASR in MATLAB and Python

This project compares MATLAB and Python implementations of **Multivariate Empirical Mode Decomposition with Artifact Subspace Reconstruction (MEMD–ASR)**. Both implementations process the same eight-channel EEG example (`Sub1`, sampled at 250 Hz). The example pairs a resting-state EEG recording with a copy containing injected artifacts, so the resting-state recording can serve as both the ASR calibration input and the evaluation reference.

## Repository layout

Extract `matlab.zip` and `Python.zip` so that `matlab/` and `Python/` sit beside this README.

| Path | Contents |
| --- | --- |
| [`matlab/pipeline.m`](matlab/pipeline.m) | Offline MATLAB MEMD–ASR pipeline |
| [`matlab/pipeline_online.m`](matlab/pipeline_online.m) | MATLAB simulation of buffered Variational Mode Decomposition with ASR (VMD–ASR) |
| [`matlab/Utils/`](matlab/Utils/) | MATLAB decomposition, ASR, and evaluation functions |
| [`Python/MEMD_Project/`](Python/MEMD_Project/) | Python pipeline, helper modules, and launcher notebook |
| `Data/Sub1/` in each language folder | Matching EEG inputs and artifact annotations |
| `MEMDResults/` in each language folder | Saved offline comparison outputs |
| [`matlab/Explanation/`](matlab/Explanation/) | Method descriptions for MEMD–ASR and VMD–ASR |
| [`comparision_Matlab_python.pptx`](comparision_Matlab_python.pptx) | Visual comparison slides |

### Input files

| File in `Data/Sub1/` | Role |
| --- | --- |
| `rest_data_filt_resamp250.edf` | Resting-state reference and ASR calibration data |
| `contaminated_data_filt_resamp250.edf` | The paired recording with injected artifacts |
| `artifact_info.mat` | Start and end sample indices for the injected artifacts in `artifact_info.position_samples` |

## Run the offline comparison

### MATLAB

Use MATLAB with the Signal Processing Toolbox and Image Processing Toolbox. Install EEGLAB with the BIOSIG extension for EDF import and export.

1. Set the MATLAB Current Folder to `matlab/`.
2. In [`pipeline.m`](matlab/pipeline.m), replace the opening setup through the `mainOutFolder` assignment with the lines below. Substitute the absolute path to your EEGLAB installation.

   ```matlab
   addpath(fullfile(pwd, 'Utils'));
   addpath('/path/to/eeglab');
   eeglab nogui;
   clear; clc;

   mainDataFolder = fullfile(pwd, 'Data');
   mainOutFolder = fullfile(pwd, 'MEMDResults');
   ```

3. Run `pipeline` in the MATLAB Command Window.

### Python

The supplied notebook records Python 3.12.10. Install the packages in the environment you will use to run the pipeline.

```bash
python -m pip install numpy scipy matplotlib pyedflib
```

In [`T1_main_memd_pipeline_matlablike_fixed.py`](Python/MEMD_Project/T1_main_memd_pipeline_matlablike_fixed.py), replace the two path assignments at the start of `main()` with paths based on the script's location.

```python
    project_root = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
    mainDataFolder = os.path.join(project_root, "Data")
    mainOutFolder = os.path.join(project_root, "MEMDResults")
```

From the repository root, run the script.

```bash
cd Python/MEMD_Project
python T1_main_memd_pipeline_matlablike_fixed.py
```

You can also run [`SUb1_matlabParity_.ipynb`](Python/MEMD_Project/SUb1_matlabParity_.ipynb) in Jupyter. Update the notebook's working directory and data path, then run all cells with the same Python environment.

## How the comparison works

The offline pipelines concatenate the reference and contaminated recordings, decompose the multichannel signal into intrinsic mode functions, and apply ASR to grouped modes. Both scripts set the ASR cutoff parameter `k` to 12 and the window `w` to 0.5 s. The evaluation aligns the recordings and computes errors separately within annotated artifact intervals and the remaining intervals.

The Python evaluation also uses cross-correlation to correct residual lag and applies a 1 Hz high-pass filter to the aligned cleaned signal. The MATLAB evaluation uses the fixed delay in `pipeline.m`. These differences matter when comparing the saved metrics and plots.

### Saved Sub1 comparison

Relative root mean square error (RRMSE) divides the RMS error by the RMS amplitude of the resting-state reference. **Before** compares the contaminated signal with the reference. **After** compares the cleaned signal with the same reference. The table shows the median across segments after taking the median across EEG channels within each segment.

| EEG intervals | MATLAB before | MATLAB after | Python before | Python after |
| --- | ---: | ---: | ---: | ---: |
| Injected artifacts (5 segments) | 2.155 | 1.526 | 2.155 | 1.410 |
| Outside injected artifacts (6 segments) | 0.283 | 0.371 | 0.283 | 0.353 |

In this example, both implementations reduced error in the artifact intervals and increased error in the intervals outside the annotations. The table uses the saved MATLAB MAT and Python JSON files in the main `MEMDResults` folders. The comparison slides show different MATLAB after-cleaning values.

### Generated files

The offline scripts use `MEMDResults/PreProcessed_Data/Sub1/all/` inside their respective language folders when configured as shown above.

| Output | MATLAB | Python |
| --- | --- | --- |
| Cleaned EEG | `data_union_resampled_clean_rt.edf` | `T1_data_union_resampled_clean_rt.edf` |
| Evaluation metrics | `rrmse_summary.csv`, `rrmse_clean_per_epoch.csv`, `rrmse_artifact_per_epoch.csv` | `T1_metrics_overall_clean_seg.json`, `T1_metrics_overall_art_seg.json`, `T1_rrmse_values_used_for_median.json` |
| Processing times | `alllatency_metrics.mat` in the parent `Sub1/` folder | `T1_latency_metrics.json` |
| Channel 1 time series | [`Figures/timeseries.png`](matlab/MEMDResults/PreProcessed_Data/Sub1/all/Figures/timeseries.png) | [`Figures/T1_timeseries.png`](Python/MEMDResults/PreProcessed_Data/Sub1/all/Figures/T1_timeseries.png) and `SavedArrays/T1_aligned_timeseries_ch1.csv` |

The bundled MATLAB `metrics_overall_clean_seg.mat` and `metrics_overall_art_seg.mat` files contain archived metrics. The corresponding MAT export lines in `pipeline.m` are commented out in the supplied script.

## Run the MATLAB VMD–ASR simulation

In [`pipeline_online.m`](matlab/pipeline_online.m), update the `Utils` and EEGLAB paths and set `mainOutFolder` to your local `matlab/VMDResults/` directory. Run `pipeline_online` from the `matlab/` folder. With the default one-second buffer, it writes to `VMDResults/PreProcessed_Data/Sub1/buffer_1s/`.

## Credits

The MATLAB decomposition and ASR routines retain their original attribution and copyright notices in the source headers. See [`namemd.m`](matlab/Utils/namemd.m), [`asr_calibrate.m`](matlab/Utils/asr_calibrate.m), and [`asr_process.m`](matlab/Utils/asr_process.m).
