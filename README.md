# EEGET-ALS Dataset (Le et al., 2024)

Raw EEG from 176 people, six patients with amyotrophic lateral sclerosis (ALS) and 170 healthy individuals, recorded while they imagined and performed simple movements or demands and then typed the matching sentence with an eye-tracking keyboard. The dataset holds 1989 EDF recordings, 66.3 hours in total.

## Source

- Dataset: EEGET-ALS Dataset, figshare version 1, https://springernature.figshare.com/articles/dataset/EEGET-ALS_Dataset/24485689/1 (DOI 10.6084/m9.figshare.24485689.v1), released under CC0.
- Data descriptor: Le et al., 2024, Scientific Data, https://doi.org/10.1038/s41597-024-03501-y

## Participants and sessions

Subject labels are the aliases of the source release: `sub-ALS01` to `sub-ALS06` are the patients and `sub-id1` to `sub-id170` the healthy individuals. Session labels follow the source visit folders (`time1` to `time10`). Healthy individuals were recorded once in a laboratory. Five patients were visited ten times at home, and `sub-ALS06` once. Every visit has nine recordings, one per scenario.

`participants.tsv` gives the group only. The source also lists age and sex, but these were not carried over: the listed age of some patients changes between visits by more than the study duration allows, and the listed ages of the healthy individuals (18 to 82) do not match the range in the paper (19 to 70).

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

`events.tsv` holds the annotations stored in each EDF file with their original wording. The movement step is spelled `Think_Acting` in some files and `Thinking and Acting` in others; the paper calls it "Acting".

## Recording

EEG was recorded with an Emotiv EPOC Flex with saline sensors: 32 channels in the 10-10 system at 128 Hz.

The EDF headers give the channel unit as mV, and `channels.tsv` repeats that. The stored amplitudes (median channel standard deviation about 70) are plausible for scalp EEG only in microvolts, so users should check the scale before using absolute values.

Eight recordings end before the scenario does, as in the source files: `sub-ALS03` visit 1 scenarios 1 (32 s), 2 (90 s), 3 (1 s) and 8 (11 s), `sub-id8` scenario 3 (4 s), `sub-id26` scenario 3 (27 s), `sub-id63` scenario 4 (22 s) and `sub-id170` scenario 4 (41 s). Their `events.tsv` files list only the annotations that start before the signal ends. The 1 s recording has none, so it has no `events.tsv`.

## Conversion

The EDF files are unchanged apart from the header: the recording field, start date and start time were replaced with neutral values. Samples, channel names, scaling and annotations are identical to the source.

The following source files are not included: 1989 eye-tracking tables (`ET.csv`), 1989 EEG timestamp lists (`EEGTimeStamp.txt`), the scenario, visit and recording-time JSON files, and one PDF describing the keyboard layout. They remain available from the source record.

## Ethics

The data descriptor states: "The experiment described in this study was approved by the Institutional Review Board in Human Research Dinh Tien Hoang Institute of Medicine, which has the operating codes as IRB-VN02010 issued by Vietnam Ministry of Health & as IRB00010830 and IORG0009080 issued by U.S. Department of Health and Human Services." It also states: "Written informed consent was obtained from all participants, including both healthy individuals and patients or their legal representatives, to permit publication of their data."

## License

CC0-1.0, as in the source record. See `LICENSE`.
