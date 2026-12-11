# EEG-BCI Dataset for Real-time Robotic Hand Control at Individual Finger Level

Source repository: https://kilthub.cmu.edu/articles/dataset/EEG-BCI_Dataset_for_Real-time_Robotic_Hand_Control_at_Individual_Finger_Level/29104040/2 (DOI: 10.1184/R1/29104040.v2). Licence: CC-BY-NC-4.0.
Associated publication: Ding et al. (2025), Nature Communications 16(1):5401, DOI: 10.1038/s41467-025-61064-x (PMC12209421).

This derivative BIDS EEG dataset contains 1024 Hz 128-channel BioSemi ActiveTwo recordings from 21 healthy adult participants (6384 runs, 246.6997 hours total) performing offline and real-time online individual-finger motor execution (`task-motorexecution`) and motor imagery (`task-motorimagery`) robotic hand BCI control.

## Scope
Converted all continuous `.mat` run structures (`eeg` + `event` + `biosemi128.elc` coordinates) into BIDS EDF (`eeg/*.edf`) with scrubbed recording timestamps (`meas_date=None`) and target finger event markers (`target_thumb`, `target_index`, `target_middle`, `target_pinky`, `trial_end`). EDF `prefiltering` (`HP:0.0Hz LP:512.0Hz N:60.0Hz`) reflects the MNE-BIDS export Nyquist/line-frequency metadata placeholder (`*_channels.tsv` `low_cutoff`/`high_cutoff` = `n/a`). Note per upstream `README.txt`: `S07/OnlineImagery_Sess05_3class_Base` runs lack upstream event markers.

## Derivatives (NeuralReport QC)
- `derivatives/neuralreport/`: automated EEG quality control and feasibility summary (`README.md`, `dataset_description.json`, sanitized inline-SVG `report.html`, and `summary.json`) generated during curation by `nemar-digestion-framework`.

## Ethics
Every experiment involving human participants have been carried out following a protocol approved by the Institutional Review Board of Carnegie Mellon University. Each participant gave informed written consent.
