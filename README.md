[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001269-blue)](https://doi.org/10.82901/nemar.nm001269)

# EEGET-ALS Dataset: EEG of six ALS patients and 170 healthy people during motor imagery, movement and eye-tracking typing (Le et al., 2024)

This EEG-only BIDS conversion includes raw EEG from 176 people, six patients with amyotrophic lateral sclerosis (ALS) and 170 healthy individuals, recorded while they imagined and performed simple movements or demands and then typed the matching sentence with an eye-tracking keyboard. The 1989 recordings (1989 EDF files) cover 221 visits and contain 238,763 seconds (66.32 hours) of EEG.

## Source

- Dataset: EEGET-ALS Dataset, figshare version 1, https://springernature.figshare.com/articles/dataset/EEGET-ALS_Dataset/24485689/1 (DOI 10.6084/m9.figshare.24485689.v1), released under CC0.
- Data descriptor: Le et al., 2024, Scientific Data, https://doi.org/10.1038/s41597-024-03501-y

The paper cites the [Figshare collection](https://doi.org/10.6084/m9.figshare.c.6910027.v1). Its sole dataset is the versioned EEGET-ALS record above. This conversion covers the EEG component only.

## Participants and sessions

The source uses pseudonymous labels for both groups. Session labels follow the source visit folders (`time1` to `time10`). Healthy individuals were recorded once in a laboratory. Five patients were visited ten times at home, and one patient was visited once. Every visit has nine recordings, one per scenario.

`participants.tsv` gives the group only. Age and sex were omitted because some reported ages vary inconsistently across visits and the age range in the source differs from the paper.

## Tasks

| Task label | Scenario | Typed sentence |
|---|---|---|
| `scenario1` | Lifting the left hand | Nâng tay trái |
| `scenario2` | Lifting the right hand | Nâng tay phải |
| `scenario3` | Lifting the left leg | Nâng chân trái |
| `scenario4` | Lifting the right leg | Nâng chân phải |
| `scenario5` | Opening the mouth | Há miệng |
| `scenario6` | Nodding the head | Gật đầu |
| `scenario7` | Shaking head | Lắc đầu |
| `scenario8` | Desiring to drink water | Tôi muốn uống nước |
| `scenario9` | Desiring to use the bathroom | Tôi muốn đi vệ sinh |

In scenarios 1 to 7 participants imagined the movement with closed eyes, then performed it, three times in alternation, and finally typed the sentence. In scenarios 8 and 9 they imagined the demand three times and typed the sentence, with no movement step. Patients performed the movements to the extent they could.

`events.tsv` holds the annotations stored in each EDF file with their original wording. The paper calls the physical task “Acting” (task ii). The EDF labels `Think_Acting` and `Thinking and Acting` mark this phase. A marker identifies the scheduled phase and does not establish whether the participant could perform the movement.

## Recording

EEG was recorded with an Emotiv EPOC Flex with saline sensors: 32 channels in the 10-10 system at 128 Hz. The paper describes two reference electrodes and places the reference behind the ear. The 32 EEG channels exclude the reference electrodes.

The EDF headers give the channel unit as mV, and `channels.tsv` repeats that. The amplitudes appear unusually large for that unit. Check the scale before using absolute amplitudes.

Eight source recordings end before the last annotated phase. The 1,988 event tables retain 21,066 annotations and omit 48 whose onsets fall outside the recorded signals. The one-second recording has no in-range events and therefore has no event table.

## File Organization

The dataset follows the BIDS EEG directory layout (176 participants, 221 sessions, 1989 recordings):

- `dataset_description.json`: dataset metadata, license (`CC0-1.0`), ethics approval, and source links.
- `participants.tsv` and `participants.json`: participant group labels (`ALS` / `healthy`).
- `events.json`: column definitions for recording-level `*_events.tsv` files.
- `sub-ALS*/ses-time*/eeg/` and `sub-*/ses-time*/eeg/`: raw EEG recordings (`*_eeg.edf`) with matching `*_eeg.json`, `*_channels.tsv`, and (for 1988 recordings) `*_events.tsv`.
- `derivatives/neuralreport/`: recording metadata and timeline QC report (`report.html`, `summary.json`).
- `CHANGES`, `LICENSE`, `README.md`: release history, license text, and documentation.

## Conversion

Each source EDF corresponds to one BIDS recording. Patient and recording fields contain placeholders, and the start date and time are neutral. The conversion preserved the samples, scaling and embedded phase annotations.

The conversion excludes 1,989 eye-tracking tables (`ET.csv`), 1,989 EEG timestamp lists (`EEGTimeStamp.txt`), 4,205 source JSON files and one PDF (`bb_determine.pdf`). They remain available from the source record.

The NeuralReport in `derivatives/neuralreport/` summarizes recording metadata and timelines. It does not assess signal quality.

## Ethics

The data descriptor states: "The experiment described in this study was approved by the Institutional Review Board in Human Research Dinh Tien Hoang Institute of Medicine, which has the operating codes as IRB-VN02010 issued by Vietnam Ministry of Health & as IRB00010830 and IORG0009080 issued by U.S. Department of Health and Human Services." It also states: "Written informed consent was obtained from all participants, including both healthy individuals and patients or their legal representatives, to permit publication of their data."

## License

CC0-1.0, as in the source record. See `LICENSE`.
