[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001401-blue)](https://doi.org/10.82901/nemar.nm001401)

# EEG-BCI Dataset for Real-time Robotic Hand Control at Individual Finger Level

This BIDS derivative contains continuous EEG and finger task events from all 21 participants in the robotic hand control study. It includes every source run for 20 participants and part of the runs for `sub-S07` (see Coverage of the source release). The conversion retained the acquisition rate of 1024 Hz and exported the source MATLAB signals to EDF and BDF. For online decoding and subsequent analyses, the authors re-referenced the EEG to the common average and downsampled it to 100 Hz. Those processed signals and the online classifier predictions and probabilities are outside this release.

## Source

Yidan Ding and Bin He released the data under CC-BY-NC-4.0 on Carnegie Mellon University’s Kilthub, version 2.

- [EEG-BCI Dataset for Real-time Robotic Hand Control at Individual Finger Level](https://kilthub.cmu.edu/articles/dataset/EEG-BCI_Dataset_for_Real-time_Robotic_Hand_Control_at_Individual_Finger_Level/29104040/2)
- Dataset DOI [10.1184/R1/29104040.v2](https://doi.org/10.1184/R1/29104040.v2)
- Please cite [Ding et al. (2025), Nature Communications 16, 5401](https://doi.org/10.1038/s41467-025-61064-x).

## Dataset contents

The 738 BIDS session directories group runs by participant and experimental condition. Several directories can represent one experimental visit. Together they contain 6,384 runs totaling 246.6997 hours according to the recording sidecars. The participant table gives the number of condition directories, runs and hours per participant.

The session labels combine the source folder terms. Movement means finger execution (`task-motorexecution`) and Imagery means imagined movement (`task-motorimagery`). Offline and Online distinguish training recordings from real-time control. Sess gives the source session number where applicable. The class count gives the number of target fingers. Base, Finetune and Smooth distinguish the base decoder, fine-tuned decoder and smoothed control. Run numbers follow the source run suffix.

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

### Coverage of the source release

The source archives hold 6,528 run files and this dataset contains 6,384 of them. The other 144 runs all belong to `sub-S07`. For the remaining 20 participants, every source run is included.

- Eight of the 144 runs are the fifth-session, three-class online imagery condition with the base decoder. The source README reports that their event markers are missing.
- The other 136 runs were not converted, and the source README reports no missing markers for them. They cover the fifth-session, three-class online imagery condition with the fine-tuned decoder (8 runs), all online movement sessions (64 runs), and all smoothed-control sessions for imagery and movement (64 runs).

`sub-S07` therefore has offline runs and most online imagery runs, but no online movement or smoothed-control runs. Those runs are available from the source record. According to the source README, 16 participants completed the additional online sessions and five did not.

## Recording and event details

All 6,384 runs have 128 BioSemi ActiveTwo EEG channels at 1024 Hz. The EEG sidecars describe the BioSemi CMS/DRL acquisition arrangement. The converter used the supplied `biosemi128.elc` cap template for electrode positions in CapTrak coordinates. Scan tables use `n/a` for acquisition time.

In 21 of the 6,384 runs, 17 to 120 channels hold one constant value for the whole recording (16 runs) or for a part of it (5 runs, 37 to 92 %). These 1,221 channel entries are marked `bad` in the channel tables of those runs, with the reason in `status_description`: sub-S04 OfflineImagery runs 25 to 32 (64 channels each), sub-S10 OfflineImagery runs 26 to 30 (47 each), sub-S13 OfflineMovement run 22 (64), sub-S05 OfflineMovement runs 31 (120, for 46 %) and 32 (120), sub-S03 OnlineImagerySess033classBase run 08 (30, for 37 %), sub-S12 OnlineImagerySess012classBase runs 07 and 08 (36 each), sub-S07 OnlineImagerySess043classFinetune run 08 (51) and sub-S18 OfflineMovement run 09 (17). These 21 runs were read completely. All others were checked in nine excerpts of two seconds, so a shorter dead stretch could be missed.

There are 2,420 execution runs and 3,964 imagery runs. Each active recording has a recording sidecar, a channel table and a pair of event files. Event onsets appear in seconds and as zero-based sample indices. Each marker has zero duration.

The event tables use the same numeric `value` for each `trial_type` throughout the dataset. The conversion originally numbered markers within runs. This release applies the offline code set to every run while preserving the event labels, samples and times.

| trial_type | value | Conditions |
| --- | ---: | --- |
| target_index | 1 | Offline and three-class online |
| target_middle | 2 | Offline |
| target_pinky | 3 | All |
| target_thumb | 4 | All |
| trial_end | 5 | All |

The source MATLAB target values follow a separate convention. The converter interpreted 1 as thumb, 2 as index, 3 as middle and 4 as pinky. The source README lists 1, 2 and 4 for online targets and describes the middle finger in the offline protocol.

Both formats store these recordings in one-second records. When a run did not fill its last record, the export repeated the final sample up to the record boundary and marked that padding with a `BAD_ACQ_SKIP` annotation inside the signal file. The padding is always shorter than one second. It is included in `RecordingDuration` and is not listed in the event tables, so exclude it from analysis. The EDF prefilter text `N:60.0Hz` records the power line frequency and does not mean that the conversion applied a notch filter.

### Large source amplitudes and precision

Some source signals contain very large excursions, reaching about 579,000 µV in absolute value. Inspect these excursions before analysis. In 100 runs the original common 16-bit EDF scale had a step above 1 µV. We converted those runs again directly from the MATLAB files to 24-bit BDF, preserving the excursions without clipping. The largest BDF step is below 0.069 µV. Across all original samples the maximum absolute difference between the decoded BDF and the source is below 0.035 µV.

Use the scan tables to select the 6,284 EDF and 100 BDF runs under the participant directories. The 100 superseded EDF exports in `sourcedata/legacy-edf/` are retained for provenance only. They represent the same runs as the BDF files and should be excluded from analysis.

## Derivatives

`derivatives/neuralreport/` contains a quality-control and feasibility report: `README.md`, `dataset_description.json`, `report.html`, and `summary.json`. The quality-control summary covers all 6,384 recordings from 21 participants (`sub-S01` through `sub-S21`). The HTML report covers metadata and event timelines for up to three participants. It gives no verdict on evoked responses or decoding.

## Directory layout

```text
dataset_description.json       Dataset metadata and provenance
README.md                      This documentation
CHANGES                        Tab-separated version history
LICENSE                        Exact CC-BY-NC-4.0 legal text with no additions
participants.tsv/json          Subject inventory and column definitions
derivatives/neuralreport/      QC report and derivative metadata
sub-*/ses-*/
  <subject>_<session>_scans.tsv
  eeg/
    *_eeg.edf or *_eeg.bdf                  Continuous 128-channel EEG recordings
    *_eeg.json                 EEG acquisition sidecars
    *_channels.tsv             Per-recording channel descriptions
    *_events.tsv/json          Event markers and their column definitions
    *_space-CapTrak_*.tsv/json Electrode coordinates and coordinate system
```

There are no processing scripts or source archives in this repository. No MATLAB or ZIP source archives are included; the active EDF and BDF recordings are retained under each subject/session `eeg/` directory.

## Ethics

[Ding et al., full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC12209421/)

> Every experiment involving human participants have been carried out following a protocol approved by the Institutional Review Board of Carnegie Mellon University. Each participant gave informed written consent.

## Recording Count and Legacy Source Files (`sourcedata/`)

This dataset contains **6384 recordings** across 21 subjects (`sub-S01` through `sub-S21`).

`sourcedata/` holds **101 files** preserving the 100 original legacy EDF exports (whose corresponding runs in `sub-*/` were reconverted from MATLAB to 24-bit BDF to resolve high-amplitude quantization) plus accompanying metadata.
