[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001372-blue)](https://doi.org/10.82901/nemar.nm001372)

# Enhancing classification of a large lower-limb motor imagery EEG dataset for BCI in knee pain patients

## What this dataset is

Raw scalp EEG (ZhenTec NT1 wireless system, 30 EEG and 2 EOG channels, 500 Hz) from 30 patients with knee pain performing left- and right-leg motor imagery in a brain-computer interface paradigm (`task-mi`), one continuous recording per session, up to five sessions per patient. This dataset holds the 118 raw session recordings of the source record; the record's preprocessed epochs, stimuli, code and questionnaire tables are not included. No filtering, re-referencing, resampling or epoching was applied in this conversion (see "Notes on the upstream documentation" for the filtering the source describes).

## Source

- Source title: Enhancing classification of a large lower-limb motor imagery EEG dataset for BCI in knee pain patients
- Source record: Zuo, Chongwen (2025). Figshare, version 3, https://doi.org/10.6084/m9.figshare.28740260.v3 (published 2025-06-20; versions 1 and 2 were not used).
- Licence of the source record: Creative Commons Attribution 4.0 International, as registered in the DataCite metadata of the version DOI (the Figshare API returns no licence field for this record). This dataset is distributed under the same licence (`CC-BY-4.0`). See the licence note below for a statement in the record's README.
- Publication: Zuo, C., Yin, Y., Wang, H., Zheng, Z., Ma, X., Yang, Y., Wang, J., Wang, S., Huang, Z., & Ye, C. (2025). Enhancing classification of a large lower-limb motor imagery EEG dataset for BCI in knee pain patients. Scientific Data, 12, 1451. https://doi.org/10.1038/s41597-025-05767-2 . Its Data Records section and reference 44 cite this exact version (10.6084/m9.figshare.28740260.v3).

## What was converted

- 118 upstream files (`sub-XX_ses-YY_task-MI.mat`, listed by the record's README as raw EEG under `upstream source (10.6084/m9.figshare.28740260.v3, not bundled here) each holding one numeric matrix whose channel names, unit and sampling rate are stated in the upstream sidecar `Task-motor-imagery_channels.tsv`, were read and written as BrainVision files (`.vhdr/.vmrk/.eeg`, IEEE float32). The first and last 30,000 samples of every recording agree with the source to float32 precision (largest relative difference 3.3e-08). Subject, session and run labels come from the upstream file names; the task label `mi` is the upstream file names' task (`task-MI`).
- Events: row 33 of the matrix (`EEG` in 113 files, `data` in 5), which the upstream README describes as "Row 33: Event labels"; `trial_type` is the integer code at the first sample of each non-zero run (35,400 events in total). The `value` column is an index assigned when the codes were read (1 to 5 for codes 2 to 6).
- Channel names and order, unit (uV) and sampling rate (500 Hz) come from the upstream `Task-motor-imagery_channels.tsv` (same order as the upstream `ZhenTec-10-10-Cap32.locs`); HEOL and HEOR are typed EOG as in that sidecar.

## What was left out

Of the record's 335 files, 217 were not converted: the 30 preprocessed epoch files under `derivatives/` (`subXX_task-MI_eeg-extraction.mat`), the 150 per-session `*_events.tsv` files (see the event-code note below), the record-level sidecars (`Task-motor-imagery_channels.tsv`, `_eeg.json`, `_events.json`, `_coordsystem.json`, `dataset_description.json`, `participants.tsv`, `participants.json`, `README.md`) and electrode file (`ZhenTec-10-10-Cap32.locs`), 14 MATLAB scripts and one Python script, result tables and figures (3 `.xlsx`, 1 `.csv`, 3 `.png`), and the stimulus images and videos (4 images, 2 `.mp4`). They remain available in the source record. `participants.tsv` here lists the subject labels only.

## Participants and sessions

- Participants: 30. The publication states that the data were collected from 30 patients with knee joint pain (18 male, 12 female, aged 24 to 45 years); the record's session files carry 30 subject labels (`sub-01` to `sub-30`). No per-participant demographics are included.
- Sessions: `ses-01` to `ses-05` as in the source file names. The publication describes five sessions per patient (150 in total); version 3 of the record holds 118 session files, all converted here (per subject label: five sessions for 18, four for 2, three for 2, two for 6 and one for 2). The record does not say why the other sessions are absent.
- Recordings: 118 continuous recordings, 38.08 h in total, measured from the converted files (18 to 27 minutes each).

## Notes on the upstream documentation

- Filtering: the record's README lists the converted session files as raw EEG. The publication states that the raw EEG signals were band-pass filtered (0.5-80 Hz) and notch filtered (50 Hz) during acquisition at 500 Hz, and that the derivative files were made with a 2-45 Hz band-pass and 50 Hz notch filter (PreProcess.m). The upstream `Task-motor-imagery_eeg.json` lists software filters (2 Hz high-pass, 45 Hz low-pass, 50 Hz notch). No further filtering was applied here.
- Event codes: `trial_type` keeps the integer codes (2, 3, 4, 5, 6) because the upstream descriptions disagree: the upstream README maps 2 and 3 to the start and end of left-leg motor imagery, 4 to rest, and 5 and 6 to the start and end of right-leg motor imagery, while the upstream `Task-motor-imagery_events.json` maps 2 and 3 to right-leg and 5 and 6 to left-leg motor imagery. The upstream per-session `*_events.tsv` files were not carried over.
- Reference: the upstream `dataset_description.json` names A1, the upstream `Task-motor-imagery_eeg.json` names Cz, and the publication states that all electrodes were referenced to CPz (ground FPz). No reference is stated in this dataset's sidecars.
- Licence: the record's README.md says the data are released under CC0; the licence registered for record version 3 (DataCite rights) is CC-BY-4.0, which is the licence used here.

## Ethics

`EthicsApprovals` quotes the publication (Methods, Subjects): "This study and experiment were approved by the Ethics Committee of Air Force Medical Center (approval number: 2024-06-PJ01)."

## Citation

Please cite the source record (Zuo, 2025, "Enhancing classification of a large lower-limb motor imagery EEG dataset for BCI in knee pain patients", Figshare, https://doi.org/10.6084/m9.figshare.28740260.v3) and the publication (https://doi.org/10.1038/s41597-025-05767-2).
