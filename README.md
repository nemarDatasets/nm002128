[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002128-blue)](https://doi.org/10.82901/nemar.nm002128)

# PROTEUS Passive BCI Campaign

## Overview
This BIDS dataset contains 32-channel EEG recordings sampled at 500 Hz from **20 human participants** and **40 sessions** (two per participant), totaling **79 distinct EEG recordings** (**13.39 hours** / 48,206 s across the 79 unique `*_eeg.json` `RecordingDuration` values). All 79 EEG recordings are stored in a **single primary format: EEGLAB `.set`** (with embedded data, montage, and c-VEP event structures). The 78 duplicate BrainVision `.vhdr`/`.vmrk`/`.eeg` copies were removed so BIDS tools count 79 EEG recordings instead of 157, alongside 79 paired `*_beh.tsv` behavioral files (**158** total recording/behavioral data files on disk).

## Study Aim and Tasks
The dataset supports research on near-invisible c-VEP-based passive brain-computer interfaces for mental workload monitoring (Cimarosto, *Journal of Neural Engineering*, doi:10.1088/1741-2552/ae4ff6). Each participant completed two experimental sessions—one in a controlled **laboratory** environment (`caliblab`, `matblab`) and one in a **flight simulator** environment (`calibsimu`, `matbsimu`):
- `caliblab` / `calibsimu`: calibration blocks performed under resting/c-VEP stimulation prior to workload tasks.
- `matblab` / `matbsimu`: Multi-Attribute Task Battery (MATB) blocks performed under varying cognitive workload levels.
- Event markers and trial-level timing are stored in the 79 `*_events.tsv` / `*_events.json` tables (with the single ambiguous `sub-s7` `ses-1` `calibsimu` row at onset 2.842 s, `trial_type` = `3`, set from `value` = `6` to `n/a` so `value` = `6` maps consistently to `trial_type` = `2` across all 20 subjects).

## Source & License
- **Source**: [10.5281/zenodo.17484295](https://zenodo.org/records/17484295) (version 1)
- **Authors**: Cimarosto, Pietro
- **License**: CC-BY-4.0 (see `LICENSE`)

## Ethics
The Zenodo depositor states: Ethics Committee of the University of Toulouse (CER), approval number `2023-749`.

The associated paper ("Near-invisible c-VEP-based passive BCI for mental workload monitoring", *Journal of Neural Engineering*, doi:10.1088/1741-2552/ae4ff6) cites approval number `2024_834`:

> Written informed consent was obtained from all participants prior to the study. The experimental protocol adhered to the Declaration of Helsinki and was approved by the ethics committee of University of Toulouse number 2024_834.

Both numbers (`2023-749` in the Zenodo depositor metadata and `2024_834` in the published paper) are preserved transparently here because the upstream archive does not clarify whether they reflect separate amendments or a typographical discrepancy.

## Acquisition Hardware & Environments
- **Device**: `LiveAmp` amplifier (`EEGReference`: `Cz`, `PowerLineFrequency`: `50 Hz`) with `Enobio` 32-channel cap (extended 10/20 layout; per-session electrode positions are provided in the 40 `*_electrodes.tsv` and 40 `*_coordsystem.json` files).
- **Correction for `sub-s19`**: The EEG filenames, sidecars, and behavioral task tables (`*_beh.tsv`) establish that `ses-1` is the **Simulator** session (`task-calibsimu`, `task-matbsimu`) and `ses-2` is the **Lab** session (`task-caliblab`, `task-matblab`). Upstream `sub-s19_sessions.tsv` had `Lab` and `Simulator` reversed in the `Environment` column and is corrected in this release. `sub-s19_sessions.tsv` `ChalderFS` values also differ from `sub-s19` `*_beh.tsv` and are preserved as released.

## Participants (Whole-Group Summary)
`participants.tsv` includes **`participant_id`, `age`, and `sex` only** (n = 20, `sub-s2` through `sub-s25`). To prevent re-identification in a 20-person cohort, individual-level education, laterality, video-game, and flight-experience columns were omitted from `participants.tsv` and are summarized here at the **whole-group level only**:
- **Laterality**: 19 right-handed (`D`), 1 left-handed (`L`).
- **Education**: 1 `Bac`, 10 `Bac+3`, 8 `Bac+5`, 1 `Bac+8`.
- **Flight experience**: 5 at level `0.0`, 10 at level `1.0`, 5 at level `2.0`.
- **Video-game questionnaire**: Q1 (`0`: 5, `1-10`: 6, `11-30`: 2, `31-60`: 1, `60+`: 6); Q2 (`0`: 12, `0-30`: 3, `30-60`: 3, `1-2`: 2); Q3 (`Y`: 5, `N`: 15); Q4 (`Y`: 14, `N`: 6).

## File Organization
- `sub-s*/ses-*/eeg/`: 79 EEGLAB `.set` recordings (32 ch, 500 Hz), 79 `*_eeg.json` sidecars (with `LiveAmp`/`Enobio` device fields), 79 `*_channels.tsv` tables, 79 `*_events.tsv` / `*_events.json` event tables, and 40 `*_electrodes.tsv` / `*_coordsystem.json` files (one pair per session).
- `sub-s*/ses-*/beh/`: behavioral files (`*_beh.tsv` / `*_beh.json`), one row per run (79 pairs).
- `sub-s*/sub-s*_sessions.tsv` and `sub-s*_sessions.json`: session metadata (`Date` redacted to `n/a`).
- `participants.tsv` and `participants.json`: `participant_id`, `age`, `sex` (20 participants).
- `phenotype/des.tsv` and `phenotype/des.json`: participant-level Dry Eye Symptom (DES) questionnaire (`participant_id` and `DES` only; `sub-s16` and `sub-s20` contain 12 of 13 items as released).
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary (79/79 `.set` recordings, 13.39 h, `report.html`).
- `LICENSE`: CC-BY-4.0 licence text.

## Recording Scope and Omissions
- **Included (79/79 unique EEG recordings)**: All 79 EEGLAB `.set` files, 79 events tables + sidecars, 40 electrode position + coordsystem files, `LiveAmp`/`Enobio` device fields, and `age`/`sex`.
- **Removed duplicate format**: The 78 paired BrainVision `.vhdr`/`.vmrk`/`.eeg` copies were removed so that each recording appears once (79 `.set` recordings total).
- **Omitted upstream auxiliary tables** (available at `https://zenodo.org/records/17484295`): **79** eye-tracking tables (`*_eyetracker.tsv/json`), **39** raw MATB task tables (`*_matbdata.tsv/json`), **18** flight-simulator telemetry tables (`*_flightsimulatordata.tsv/json`), and **18** flying-metrics tables (`*_flyingmetrics.tsv/json`) were omitted to keep this release focused on the core EEG/BIDS dataset and behavioral summary tables.
- **`sub-s4` `ses-2`**: contains `calibsimu` only; upstream notes that the MATB XDF files were corrupted for `matbsimu`, so performance could not be computed.
