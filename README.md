[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001676-blue)](https://doi.org/10.82901/nemar.nm001676)

This raw conversion contains all 44 deposited face-perception EEG recordings with their source event tables; participant descriptive data and experimental documents are omitted.

# EEG latinus Model: An EEG Dataset of Face Perception in Autism Spectrum Disorder

Pinned source: https://doi.org/10.5281/zenodo.21643179. This conversion follows the CC-BY-4.0 license declared by this Zenodo release. The embedded original BIDS metadata instead says CC0; both declarations are permissive, and the registry version is cited here with attribution. Authors are all five registry creators in registry order.

Scope
All 44 EEGLAB SET recordings and their 43 external FDT companions are converted to 44 BrainVision triplets; one SET stores its signal internally. All 44 source event tables are retained as event rows. The 44 source participant folders remain 44 distinct participants, using replacement labels with no released crosswalk. The registry reports 10 ASD and 34 control participants, including seven recordings with poor quality; no participant is excluded here based on group or data quality. The 2018 paper analyzes ten ASD and sixteen controls selected from a measured control sample of 29, while the registry release includes 44 recordings. This conversion represents the complete deposited release rather than only either paper analysis sample. Group and clinical questionnaire information are omitted.

Native SET/FDT containers, original participant tables, original coordinate tables/JSON, four PDF documents, two text documents, XLS/XLSX workbooks, the outer archive and two nested experimental-material ZIPs are omitted. The nested experimental-material contents are also omitted. Source channel names, hardware/reference metadata and event definitions are retained in sanitized sidecars. No native EEGLAB history, source computer paths, participant initials, dates, source subject labels or raw metadata objects are copied into the release.

Channels and units
Each recording has 40 channels: 36 scalp EEG and four ocular leads HEOL, HEOR, VEOU, VEOL classified as EOG. The original sidecars count all 40 as EEG, while source channel type entries are n/a; the conversion separates the four explicitly named ocular channels. Source channel tables declare n/a units. To avoid asserting undocumented calibration, source EEGLAB numeric values are stored as float32 with n/a units in both BrainVision headers and channel tables. The reader default microvolt assumption is undone before export. Acquisition and deposited sampling rates are taken from each SET header: [1000.0] Hz. Output durations are measured from sample counts, not copied from source JSON durations. Total: 14.994411111 recording hours. Source processing functions detected in EEGLAB histories: none beyond import and channel-location editing. No filtering, resampling, rereferencing or artifact correction is performed during conversion.

Tasks and events
The FacePerception task label is preserved from upstream. The task asks whether photographic, schematic and Mooney stimuli look like faces. All 39730 deposited event rows retain onset, duration, sample and value. trial_type names come from the supplied event dictionary: face/nonface responses and named stimulus categories; no meanings are invented for other codes. n/a durations remain n/a. No stimulus media are included or referenced as files.

Ethics
The associated 2018 study paper states verbatim:
The Ethics Committee of the University of Coimbra approved all
procedures which were in accordance with the declaration of Hel-
sinki.
Source: https://doi.org/10.1016/j.clinph.2018.01.072. The original 2016 article reports approval by local ethics committees without naming the board.

Quality-control outputs
The light-tier NeuralReport output consists of derivatives/neuralreport/dataset_description.json, derivatives/neuralreport/summary.json, derivatives/neuralreport/report.html and derivatives/neuralreport/README.md. The HTML is a compact rendering of the summary. These outputs do not establish task-related signal validity; no per-channel good/bad assessments are asserted by this conversion.
