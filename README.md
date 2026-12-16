# The HBN-EEG Dataset: Not for Commercial Use
This is **HBN-EEG Not for Commercial Use**, part of the EEG and Eye-Tracking Section of the Child Mind Institute Healthy Brain Network (HBN) Project, curated into the Brain Imaging Data Structure (BIDS) format. This dataset is part of a larger initiative to advance the understanding of child and adolescent mental health through collecting and analyzing neuroimaging, behavioral, and genetic data (Alexander et al., Sci Data 2017).

HBN-EEG is published as one dataset per release (Releases 1-11 and the Not-for-Commercial-Use release, listed below), all prepared with the same conversion. This dataset: **447 participants, 3521 EEG recordings, 3258 of them with eye tracking**.

## Data Description
This dataset comprises electroencephalogram (EEG) data and behavioral responses collected during EEG experiments from >3000 participants (5-21 yo) involved in the HBN project.

### Tasks
The HBN-EEG dataset includes EEG recordings from participants performing six distinct tasks, which are categorized into passive and active tasks based on the presence of user input and interaction in the experiment.

#### Passive Tasks
1. **Resting State**: Participants rested with their heads on a chin rest, following instructions to open or close their eyes and fixate on a central cross.

2. **Surround Suppression**: Participants viewed flashing peripheral disks with contrasting backgrounds, while event markers and conditions were recorded.

3. **Movie Watching**: Participants watched four short movies with different themes, with event markers recording the start and stop times of presentations.

#### Active Tasks
4. **Contrast Change Detection**: Participants identified flickering disks with dominant contrast changes and received feedback based on their responses. Each run has 24 targets (12 left, 12 right); each target follows an inter-target interval (`contrastTrial_start` to target onset) of 2.8, 4.4 or 6.0 s, 8 trials each in random order (stimulus logs). Feedback was shown at the end of each target, for 400 ms: a smiley face after a correct click, a sad face after an incorrect click or no click (Langer et al., Sci Data 2017). In most runs the target lasted 2.4 s (a 1.6 s contrast ramp and a 0.8 s return), so the feedback came 2.4 s after target onset. In `events.tsv` the feedback type is recorded in the `feedback` column of the button-press rows; a missed target has no press row, and its sad face is not logged as a separate event. In 8 of the 784 runs (Not for Commercial Use 8), trials ran faster than designed: the target lasted about 1.64 s and the intervals about 1.9, 3.0 and 4.1 s (all about 0.68 of the design), both in the events and in the stimulus computer's own log; in 7 of these runs all or nearly all trials (at least 90%; 7 all), and in 1 only some. The task parameters logged in these runs are the same as in the others, and the cause is not recorded. The EEG shows that the whole trial, including the flicker, ran about 1.46 times faster: in the fast runs the flicker frequencies measured in the EEG spectra are a median of 29.25 and 36.75 Hz instead of the designed 20 and 25 Hz. This is consistent with a display refreshing faster than the 100 Hz the task assumed (about 146 Hz); the display used is not recorded. The timing of each trial can be read from the `onset` of the target and `contrastTrial_start` rows.

5. **Sequence Learning**: Participants memorized and repeated sequences of flashed circles on the screen, designed for different age groups. The response times of this task were not stored (CMI): `events.tsv` gives, per learning block, the sequence the participant reported (`user_answer`) and the correct one (`correct_answer`), but not when each response was made.

6. **Symbol Search**: Participants performed a computerized symbol search task, identifying target symbols from rows of search symbols.

### Contents
* **EEG Data:** High-density EEG (128 channels plus the Cz reference, 500 Hz) in 24-bit BDF format (`*_eeg.bdf`), recorded with a 128-channel HydroCel Geodesic Sensor Net (Magstim EGI) and Net Station 5.4.2 (recording room 1) or 4.5.7 (room 2); the recording room per participant is not available. No notch or other software filter was applied to the released data, and 60 Hz line noise is present in most recordings: in a 318-recording sample across all releases and tasks (311 measurable), the 60 Hz power spectral density of the median channel was a median of about 1,200 times that of the neighbouring frequencies (above 2 times in 96% of the measurable recordings, 299 of 311). The data were not filtered or resampled; the stored values have 24-bit precision.
* **Electrode positions:** Electrode positions follow the standard HydroCel Geodesic Sensor Net 128-channel layout (available as `GSN-HydroCel-129` in EEGLAB and MNE); measured positions will be added later.
* **Recording pauses and file ends:** The recordings of a session were cut from one continuous EGI Net Station recording. A `break cnt` event inside a file (not on its first or last sample) marks a point where the recording was paused and resumed; these files have `RecordingType` `discontinuous` in their `eeg.json` and an EEGLAB `boundary` row at the same onset in `events.tsv`, so that EEGLAB treats the pause as a discontinuity. Some of these files contain, after the pause, events whose codes do not occur before it. These parts are kept as recorded. Where two files of a session were cut at the same point, the last sample of one file appears to equal the first sample of the next. EEGLAB `boundary` rows that fell past the last sample of a file are not included in `events.tsv`.
* **Behavioral Responses:** Participant responses during EEG tasks, including reaction times and accuracy, are included with the EEG data in the `events.tsv` files.
* **Eye-Tracking Data:** 3258 eye-tracking recordings (SMI eye trackers), aligned to the EEG clock and stored next to their EEG run as BIDS physio files. See the Eye tracking section.

### Special Features
* **Hierarchical Event Descriptors (HED):** Events, including the EEG events and the behavioral events, have clear explanations, including proper HED annotation suitable for systematic meta and mega analysis of the data. The acquisition event `break cnt` marks the start of an EGI Net Station recording epoch, i.e. a continuous recording segment; a recording that was paused and resumed has one per segment. Not every recording contains one.
* **P-Factor, Attention, Internalization and Externalization:** Derived from the CBCL questionnaire, these factors provide valuable insights into the psychopathology of the participants, adding a rich layer of interpretation to the EEG and behavioral data.
* **Data quality and availability:** We performed minimal quality control to ensure that the data was not corrupted, each task had its necessary events, and was ready for preprocessing. The results of this quality control are available in the `participants.tsv` file. Its values are described under *Task availability* below. 8 recordings of 4 participants are `no_signal` (no usable EEG; reasons in `code/availability_reasons.tsv`); 7 of them (7 with all channels constant) have all channels marked `bad` in `channels.tsv` (`status` column). All are included.

## Task availability
The task columns of `participants.tsv` (`RestingState`, `DespicableMe`, `FunwithFractals`, `ThePresent`, `DiaryOfAWimpyKid`, `symbolSearch`, `seqLearning6target`, `seqLearning8target`, `contrastChangeDetection_1`, `contrastChangeDetection_2`, `contrastChangeDetection_3`, `surroundSupp_1`, `surroundSupp_2`) give one value per participant and task, the first that applies:

- `unavailable` (2290 cells): no EEG recording of this task in the dataset.
- `no_signal` (8 cells): recording included, but without usable EEG (all channels lost, flat or at the amplifier limits).
- `no_events` (0 cells): recording included, but none of the task's own events.
- `missing_events` (25 cells): task events present, but some required ones absent or fewer than the task design.
- `available` (3488 cells): recording included, with usable EEG and the task's events (reasons that leave it usable are listed in code/availability_reasons.tsv).

`code/availability_reasons.tsv` lists every reason that applies to a cell, with what triggered it. Reasons that leave the recording `available` (cells): `extra_events` (72); `other_task_data` (354); `recorded_250hz` (0); `narrowband_interference` (60); `duplicated_block` (28); `qc_caution` (0).

## Eye tracking

Eye tracking (ET) was recorded alongside the EEG with commercial remote eye trackers, on a separate
computer and clock. Both systems received the same task trigger codes. Every ET recording in this
dataset has been aligned to its EEG run by these trigger codes and is stored next to it in `eeg/`,
following the BIDS physiological recordings / eye-tracking specification:

    sub-<label>/eeg/sub-<label>_task-<task>[_run-<n>]_recording-eye1_physio.tsv.gz   (+ .json)
    sub-<label>/eeg/sub-<label>_task-<task>[_run-<n>]_recording-eye1_physioevents.tsv.gz (+ .json)
    (same for recording-eye2)
    sub-<label>/eeg/sub-<label>_task-<task>[_run-<n>]_events.json   (StimulusPresentation)

`eye1` is the left eye and `eye2` the right eye. Timestamps (first column) are in **seconds on the
EEG clock**: t = 0 is the first EEG sample of the run.

### Systems and sampling rates
| System | Nominal rate | Effective rate | Notes |
|---|---|---|---|
| SMI iView X (system "egi") | 120 Hz | 120 Hz; ~15 Hz while tracking is lost | gaze, pupil diameter, head position |
| SMI RED-n Scientific (2 units) | 60 or 30 Hz | as nominal | gaze, pupil diameter, 3-D eye position |

`SamplingFrequency` in each sidecar is the effective rate measured from the timestamps. The header
value is kept as `SamplingFrequencyHeader`. Samples are written exactly as recorded, never resampled
or interpolated. Gaps (intervals longer than 3× the median interval) are summarized per recording in
the sidecar field `SampleGaps`.

Raw device columns are kept. Where a device name clashes with a reserved BIDS column name it is
prefixed with `device_`. Device-detected fixations, saccades and blinks and the trigger messages are
in `physioevents`.


### Screen geometry
`ScreenResolution` (the calibration area, in pixels) and `ScreenSize` (the stimulus dimension, in m) are given
per recording in the run's `events.json` (`StimulusPresentation`), as written in the header of the
eye-tracker file. `ScreenResolution` is also in the physio sidecar. Gaze coordinates are pixels of that
area, with the origin at the top left. Resolutions: 800 × 600 (3258 recordings). On the RED-n setups with a widescreen
monitor the gaze pixels are in 1440 × 900 or 1600 × 900, and the 800 × 600 stimulus is shown centred and
unscaled. In 0 recordings the shape of `ScreenSize` (4:3 or widescreen) differs
from that of `ScreenResolution`; both are kept as recorded, and the run's `events.json` has a
`ScreenGeometryNote`.

### Alignment to the EEG
Each recording was mapped to the EEG clock with a linear model, t_eeg = a + b·(t_eye − t_ref) (offset plus
clock drift), fitted on the trigger codes present in both the ET file and the EEG events:
1. an offset vote over all same-code ET/EEG pairs;
2. one-to-one nearest same-code matching;
3. a least-squares fit with iterative outlier rejection.
The first codes in an ET file are often logged in a burst when recording starts, and the fit
rejects them.

Each recording gets a grade (`AlignmentToEEG` in the physio sidecar). The tolerance is
max(2 effective sample periods, 10 ms):
- **A**: ≥ 10 matched codes, 95th-percentile residual within tolerance, unambiguous offset
- **B**: ≥ 2 matched codes, 95th-percentile residual within tolerance
- **C**: trigger-code fit outside these bounds (loose fit, or drift > 100 ppm)
- **D**: no usable codes (a blink-based offset only). **Not included.**
- **F**: not aligned. **Not included.**

Alignment was checked independently against blinks. Blinks detected by the eye tracker and in the
EEG (a vertical-EOG detector and BLINKER; a recording passes if either detector agrees) coincide at
near-zero lag after alignment. Of the included recordings with usable blinks, 83.6% pass
(2664 of 3186). The per-recording outcome (pass, fail, inconclusive, or na when there
are no usable blinks) is in `AlignmentToEEG.BlinkValidation` and in `alignment_qc.tsv`.

ET sample times also include a constant ET-to-EEG latency L per recording, estimated from saccades in the
horizontal EOG, which the trigger fit does not capture: t = a + b·(t_ET − t_ref) + L, with a =
`TriggerFitOffsetSeconds`, b = 1 + `DriftPPM`·10^-6 and t_ref = `ReferenceDeviceTime` (physio sidecar
`AlignmentToEEG`; `OffsetSeconds` = `TriggerFitOffsetSeconds` + `LatencySeconds`). Trigger rows in
`physioevents` are not shifted by L.

**Within-recording drift of SMI eye-tracker sample times (known limitation).** The ET timestamps map the
eye-tracker clock onto the EEG clock with a linear fit to the shared trigger codes, t = a + b*(t_ET - t_ref) + L
(sidecar AlignmentToEEG). The fit aligns the trigger codes. An independent check against eye movements in the EEG
(horizontal-EOG saccades) shows that the eye samples do not follow the fitted drift b (DriftPPM).
- Within a recording, the saccade lag changes in proportion to DriftPPM: per recording, slope = k x DriftPPM.
- In dense-anchor recordings (non-movie tasks with >= 20 matched trigger codes, alignment grade A), k is:
  - -0.81 [95 % CI -0.96, -0.67] for SMI RED-n unit RNX1023401;
  - -1.31 [-1.74, -0.96] for RNX1023402;
  - -0.83 [-1.29, -0.36] for SMI iView X;
  - about -1.0 over all of them after correction for fit noise.
- Median slope vs median DriftPPM: RNX1023401 -22 vs 17.4 ppm and RNX1023402 -50 vs 46.2 ppm, i.e. close to
  -1 x DriftPPM. SMI iView X shows only -3 vs 12.9 ppm, so its typical recording has little trend.
- In movie recordings (the 4 movie tasks; few trigger codes) k is -0.69 [-0.85, -0.58].
- The mean alignment is unaffected, because L is calibrated on whole-recording saccade lags. The error is a linear
  trend about mid-recording.
- Size at the recording ends (|k x DriftPPM x span / 2|), median (95th percentile; maximum over grade A/B):
  - RNX1023401: 1.6 ms (4.1; 10.6);
  - RNX1023402: 6.2 ms (9.5; 29.5);
  - iView X: 1.4 ms (2.5).
  - A 60 Hz frame is 16.7 ms. Trigger rows are not affected.
- The cause is not established. In the raw SMI exports the trigger codes are message rows stamped separately from
  the samples (consistent with, but not proof of, different clocks for samples and messages).
- Optional correction for RED-n: t' = t - DriftPPM*1e-6 * (t - t_mid), with t_mid = (first + last ET sample time) / 2.
  - Apply it to the samples and to device fixations, saccades and blinks, not to trigger rows. It keeps the mean
    alignment only approximately: t_mid is the midpoint of the ET span, not of the EEG overlap (within about
    0.7 ms).
  - Its effect on the trend is predicted, not measured. By the estimator's linearity it should leave a median
    residual slope of about -5 ppm (RNX1023401) and -4 ppm (RNX1023402) in dense-anchor recordings.
  - In movie recordings, where k is about -0.7, it over-corrects by about 0.3 x DriftPPM.
  - It is not offered for iView X, where it would over-correct the typical recording (median slope -3 ppm against
    a median DriftPPM of 12.9).
  - Import functions for these files (Python and MATLAB/EEGLAB), planned for release with the EEG-BIDS import
    functions, provide it as an option, off by default: `sample_drift='b1'` in Python, `'sampledrift','b1'` in
    MATLAB/EEGLAB.

### Cropping and calibration
ET is exported for the window [EEG start − 30 s, EEG end] (sidecar `CropWindowEEGSeconds`). The
~35 s five-point ET calibration happens inside the EEG run, but before the ET task recording starts,
so the ET task files hold no calibration samples. The calibration geometry from the SMI file header
is kept in the sidecar.

### Quality-control derivatives
`derivatives/eyetracking-alignment/alignment_qc.tsv` has one row per included recording: system,
effective rate, method, grade, offset, drift, matched codes, residual, blink validation and sample
gaps. `alignment_excluded.tsv` lists the ET recordings that are not included (grades D and F)
and why. Per-participant availability and blink-latency columns are in `participants.tsv`
(`eyetracker`, `et_runs`, `et_runs_aligned`, `et_grade_*`, `et_blink_latency_*`).

### Coverage
Of 3271 SMI ET recordings (426 participants) with an EEG run in this dataset,
3258 (99.6%; 424 participants) are aligned by trigger codes and
included. Grades: A 65.2%, B 34.3%, C 0.2%; not included: D 1 recording(s), F 12
recordings. Included by system: SMI RED-n Scientific 99.6%, SMI iView X 99.8%. Grade-A residual (95th percentile, median over recordings):
3.1 ms (SMI RED-n Scientific), 1.0 ms (SMI iView X).

## HBN-EEG releases
HBN-EEG is published as the following datasets:

| Release | Dataset | Participants | Recordings |
|---|---|---|---|
| Release 1 | [on005505](https://doi.org/10.82901/nemar.on005505) | 136 | 1342 |
| Release 2 | [on005506](https://doi.org/10.82901/nemar.on005506) | 150 | 1405 |
| Release 3 | [on005507](https://doi.org/10.82901/nemar.on005507) | 184 | 1812 |
| Release 4 | [on005508](https://doi.org/10.82901/nemar.on005508) | 324 | 3342 |
| Release 5 | [on005509](https://doi.org/10.82901/nemar.on005509) | 330 | 3326 |
| Release 6 | [on005510](https://doi.org/10.82901/nemar.on005510) | 135 | 1227 |
| Release 7 | [on005511](https://doi.org/10.82901/nemar.on005511) | 379 | 3090 |
| Release 8 | [on005512](https://doi.org/10.82901/nemar.on005512) | 257 | 2320 |
| Release 9 | [on005514](https://doi.org/10.82901/nemar.on005514) | 295 | 2885 |
| Release 10 | [on005515](https://doi.org/10.82901/nemar.on005515) | 533 | 2515 |
| Release 11 | [on005516](https://doi.org/10.82901/nemar.on005516) | 430 | 3396 |
| Not for Commercial Use | [nm000103](https://doi.org/10.82901/nemar.nm000103) | 447 | 3521 |

1 recording is not included because its EEG file could not be converted:

* `sub-NDARHC287ZF4_task-seqLearning6target`: 33,259 corrupted samples (about 4e36 uV) on 3 channels in the last quarter of the recording

## Copyright and License
This dataset is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0) (see `LICENSE`). Please cite the dataset paper (https://doi.org/10.1101/2024.10.03.615261) as well as the original HBN publication (https://dx.doi.org/10.1038/sdata.2017.181).

## Acknowledgments
We would like to express our gratitude to all participants and their families, whose contributions have made this project possible. We also thank our dedicated team of researchers and clinicians for their efforts in collecting, processing, and curating this data.
