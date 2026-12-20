# EEG-BCI Dataset for Real-time Robotic Hand Control at Individual Finger Level

This is a derivative BIDS EEG dataset converted from the Carnegie Mellon University Kilthub release [EEG-BCI Dataset for Real-time Robotic Hand Control at Individual Finger Level](https://kilthub.cmu.edu/articles/dataset/EEG-BCI_Dataset_for_Real-time_Robotic_Hand_Control_at_Individual_Finger_Level/29104040/2), DOI: 10.1184/R1/29104040.v2, version 2. The source dataset is attributed to Yidan Ding and Bin He. The associated publication is Ding et al. (2025), *Nature Communications* 16(1):5401, DOI: 10.1038/s41467-025-61064-x ([PMC12209421](https://pmc.ncbi.nlm.nih.gov/articles/PMC12209421/)). The dataset is licensed CC-BY-NC-4.0.

## Dataset contents

`DatasetType` is `derivative` because the upstream FieldTrip MATLAB run files were converted to BIDS-compatible EDF run files and accompanied by BIDS sidecars, event tables, and electrode coordinates; this is not an unprocessed source-recording distribution.

The dataset contains exactly 21 anonymized subjects, `sub-S01` through `sub-S21`, with 738 sessions and 6384 continuous EEG recordings totaling 246.6997 hours. Subject-level session and run totals are recorded in `participants.tsv` and described by `participants.json`.

The exact session labels present in the repository are:

- `OfflineImagery`, `OfflineMovement`
- `OnlineImagerySess012classBase`, `OnlineImagerySess012classFinetune`, `OnlineImagerySess013classBase`, `OnlineImagerySess013classFinetune`
- `OnlineImagerySess022classBase`, `OnlineImagerySess022classFinetune`, `OnlineImagerySess023classBase`, `OnlineImagerySess023classFinetune`
- `OnlineImagerySess032classBase`, `OnlineImagerySess032classFinetune`, `OnlineImagerySess033classBase`, `OnlineImagerySess033classFinetune`
- `OnlineImagerySess042classBase`, `OnlineImagerySess042classFinetune`, `OnlineImagerySess043classBase`, `OnlineImagerySess043classFinetune`
- `OnlineImagerySess052classBase`, `OnlineImagerySess052classFinetune`, `OnlineImagerySess053classBase`, `OnlineImagerySess053classFinetune`
- `OnlineMovementSess012classBase`, `OnlineMovementSess012classFinetune`, `OnlineMovementSess013classBase`, `OnlineMovementSess013classFinetune`
- `OnlineMovementSess022classBase`, `OnlineMovementSess022classFinetune`, `OnlineMovementSess023classBase`, `OnlineMovementSess023classFinetune`
- `OnlineSmoothImagery2classBase`, `OnlineSmoothImagery2classFinetune`, `OnlineSmoothImagery2classSmooth`
- `OnlineSmoothImagery3classBase`, `OnlineSmoothImagery3classFinetune`, `OnlineSmoothImagery3classSmooth`
- `OnlineSmoothMovement2classBase`, `OnlineSmoothMovement2classFinetune`, `OnlineSmoothMovement2classSmooth`
- `OnlineSmoothMovement3classBase`, `OnlineSmoothMovement3classFinetune`, `OnlineSmoothMovement3classSmooth`

Not every subject has every session label; the exact per-subject inventory is the set of `ses-*` directories and the counts in `participants.tsv`. In particular, the upstream `S07/OnlineImagery_Sess05_3class_Base` condition is not present in this converted checkout because its upstream runs lacked event markers.

## Recording and event details

- All 6384 recordings are BioSemi ActiveTwo continuous EEG with exactly 128 EEG channels per recording and a sampling rate of exactly 1024 Hz. The same values are present in every `*_eeg.json` and `*_channels.tsv` recording description.
- The recordings use `task-motorexecution` for 2,420 runs and `task-motorimagery` for 3,964 runs. The task labels describe offline and real-time online robotic hand control at the individual-finger level.
- Each run has an EDF file, EEG sidecar, channels table, events TSV, and events JSON. Event markers are `target_thumb`, `target_index`, `target_middle`, `target_pinky`, and `trial_end`; the corresponding event codes are 4, 1, 2, 3, and 5, respectively. Event onsets are in seconds and samples, with zero-duration impulse events.
- Recording timestamps are scrubbed (`acq_time` is `n/a` in `*_scans.tsv`; EEG sidecars do not expose an acquisition date).
- Electrode coordinates use the BIDS `CapTrak` coordinate-system files and the `biosemi128.elc` placement.

## Derivatives

`derivatives/neuralreport/` contains a quality-control and feasibility report: `README.md`, `dataset_description.json`, `report.html`, and `summary.json`. Its report sampled 210 of the 6384 recordings for waveform/PSD figures and verified all 6384 EDF headers and durations.

## Directory layout

```text
dataset_description.json       Dataset metadata and provenance
README.md                      This documentation
CHANGES                        Tab-separated version history
LICENSE                        Official CC-BY-NC-4.0 license text
participants.tsv/json          Subject inventory and column definitions
derivatives/neuralreport/      QC report and derivative metadata
sub-*/ses-*/
  <subject>_<session>_scans.tsv
  eeg/
    *_eeg.edf                  Continuous 128-channel EEG recordings
    *_eeg.json                 EEG acquisition sidecars
    *_channels.tsv             Per-recording channel descriptions
    *_events.tsv/json          Event markers and their column definitions
    *_space-CapTrak_*.tsv/json Electrode coordinates and coordinate system
```

There are no processing scripts or source archives in this repository. No MATLAB or ZIP source archives are included; the converted EDF recordings are retained under each subject/session `eeg/` directory.

## Ethics

Every experiment involving human participants was carried out under a protocol approved by the Institutional Review Board of Carnegie Mellon University. Each participant gave informed written consent.
