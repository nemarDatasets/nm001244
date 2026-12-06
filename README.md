[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001244-blue)](https://doi.org/10.82901/nemar.nm001244)

# Forster et al., 2025, Pre-stimulus beta power mediates explicit and implicit perceptual biases in distinct cortical areas

Source repository: https://edmond.mpg.de/dataset.xhtml?persistentId=doi:10.17617/3.ENMTDJ (DOI: 10.17617/3.ENMTDJ). Licence: CC0-1.0.
Associated publication: Forster et al. (2025), Communications Psychology, DOI: 10.1038/s44271-025-00265-y (PMC12182587).

This derivative BIDS EEG dataset contains 1000 Hz BrainVision recordings from 83 healthy adult participants (43 in Study 1 `ses-expecon1` and 40 in Study 2 `ses-expecon2`; 68.5194 hours total) performing a near-threshold somatosensory detection and confidence rating task. Per the upstream Edmond deposit (`ReadMe_EEG.txt`), the original BrainVision actiCAP recordings (acquired at 2500 Hz in Study 1 and 1000 Hz in Study 2) were concatenated across 5 experimental blocks via MNE `raw_concatenate()` with Study 1 downsampled to 1000 Hz and Study 2 recorded at 1000 Hz (online bandpass filter 0.015–1000 Hz, electrode impedances <= 10 kΩ per PMC12182587, correcting the '10 kHz' typo in `ReadMe_EEG.txt`; ground on forehead between Fp1 and Fp2).

## Scope
All 43 Study 1 participants (`raw_concatenated_expecon1_anon`) and 40 Study 2 participants (`raw_concatenated_expecon2_anon`) with intact `.fif` recordings are converted to BrainVision BIDS (62 scalp EEG channels, `ECG`, `VEOG`, plus respiration belt `Resp` in Study 2). Participant `sub-078` (upstream `T875UW`) in Study 2 is retained because its recording is in the deposited raw archive; upstream `prepro.py` documents a stimulation device issue for this participant. The paper reports analyses of 43 (Study 1) and 39 (Study 2) participants, so this dataset holds one more Study 2 recording than the paper analysed.

## Label Key
- `ses-expecon1`: Study 1 mini-block cued stimulus probability design (720 target trials across 5 blocks).
- `ses-expecon2`: Study 2 trial-by-trial cued stimulus probability design (600 target trials across 5 blocks).
- `task-somatosensory`: Near-threshold electrical finger stimulation detection + confidence rating.

## Derivatives (NeuralReport QC)
- `derivatives/neuralreport/`: automated EEG quality control and feasibility summary (`README.md`, `dataset_description.json`, sanitized inline-SVG `report.html`, and `summary.json`) generated during curation by `nemar-digestion-framework` (`NeuralReport` light tier). This directory is not part of the upstream Edmond deposit.

## Ethics
Both studies were approved by the Ethics Committee of the University of Leipzig’s Medical Faculty (462/15-ek).

## Conversion Notes
- Subjects were relabelled from the upstream 6-character pseudonyms to sequential codes `sub-001`..`sub-083` (order: Study 1 then Study 2, sorted by upstream pseudonym); the upstream pseudonym is kept in `participants.tsv` (`upstream_id`) so rows can be matched to the upstream behavioral CSV files.
- Converted concatenated MNE `.fif` files to BrainVision (`.vhdr`, `.vmrk`, `.eeg`) with `CACS-64_REF.bvef` channel locations, typed `ECG`/`VEOG`/`Resp` channels, scrubbed `meas_date`/`acq_time`, and aligned cleaned behavioral CSV columns onto matching `Stimulus/S  2` events.
- Removed MNE `BAD boundary` / `EDGE boundary` markers and `ControlBox is not connected via USB` comment annotations; retained `NewSegment` block boundaries.

## Behavioral & Trigger Edge Cases
- `sub-078` (`T875UW`): upstream `prepro.py` documents a stimulation device issue; all 599 `Stimulus/S  2` rows have `'n/a'` behavioral columns.
- `sub-020` (`ses-expecon1`): contains 576 `Stimulus/S  2` triggers (one 144-trial block absent upstream), plus 35 Study-1 and 12 Study-2 missing-trigger trials across the cohort.
- `stimulus_intensity_mv`: follows `ReadMe_behavioraldata.txt` unit `'mV'`; note `PMC12182587` describes stimulation intensity in `'mA'` (`1.0-3.0 mA`).
- See `sourcedata/README` for the Edmond v3.0 file inventory.
