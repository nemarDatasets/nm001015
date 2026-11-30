[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001015-blue)](https://doi.org/10.82901/nemar.nm001015)

# Data from: Fine-grained neural coding of bodies and body parts in human visual cortex

## What this dataset is

Local field potentials from 96-channel Utah arrays implanted in or near the extrastriate body area of two epilepsy surgery patients, recorded with a Blackrock Neuroport system while they viewed images of bodies, body parts and control stimuli (Dryad release for the PNAS 2024 paper cited below). The source release is trial-cut: each pickle file is a list of trials, and each trial holds 801 LFP samples at 1000 Hz per electrode together with spike times. This dataset holds the LFP only, as epochs stored back to back (`RecordingType` is `epoched`, `EpochLength` 0.801 s); every epoch starts with a BrainVision `New Segment` marker. It is not a continuous recording.

Tasks are the source experiment folders (`abstractbodies`, `bodyparts`, `categorbodies`, `ebalocalizer`, `rotationtolerance`); `acq-silhouettes` are the source `Session_Silhouettes_*` files; runs follow the source parts (P1, P2).

## Source and license

- Source record: https://datadryad.org/dataset/doi:10.5061/dryad.2v6wwpzz0 (doi:10.5061/dryad.2v6wwpzz0)
- License on the source record: CC0 1.0
- Paper: https://doi.org/10.1073/pnas.2408871121 (preprint https://doi.org/10.1101/2024.02.09.579107)

## Conversion for NEMAR

Each source trial's `lfpA` arrays were written unchanged, one epoch after another. `events.tsv` gives, per epoch, the stimulus name (`current_stimul_name`), the source session-clock times (`start`, `photoEvents`) and the response field (`answer`).

## Known limitations

- Amplitude unit: the source does not state one. Values are written as stored and `units` is `n/a` (typical channel s.d. is 60-170 in stored units).
- Position of the stimulus inside an epoch: in some source files the trial `start`/`stop` span equals the stored LFP length (801 ms), and there the stimulus onset is marked (301 ms into the epoch). In the other files the span is 900 ms for 801 stored samples, so the stimulus position cannot be derived from the source fields and only the epoch start is marked (`onset_marks` column).
- Source entries `elec97`-`elec99` are not described by the source README (which describes 96 electrodes); they are kept and typed MISC.
- The two `BodyParts/*/Session1_SUA.pkl` source files (single-unit files) also carry an LFP field (651 and 701 samples per trial, with a 900 ms `start`/`stop` span). Their timing cannot be reconciled with the other files and they are not included here.
- Spike times (`muaA` and single units) are not included.
- Electrode coordinates, reference and filter settings are not provided by the source (`n/a`). No participant demographics are provided.

## Ethics

> We obtained ethical approval (study number s53126) for conducting microelectrode recordings using the Utah array in patients with epilepsy. The study protocol (s53126) was approved by the local ethical committee (Ethische Commissie Onderzoek UZ/KU Leuven). The study was carried out in accordance with the principles of the Declaration of Helsinki, the principles of good clinical practice, and all applicable regulatory requirements set by the Federal Agency for Medicines and Health Products (FAGG). Written informed consent was obtained from the patients on the evening prior to their surgery.

Source of this statement: Garcia Ramirez et al., PNAS 2024, doi:10.1073/pnas.2408871121 (Europe PMC PMC11665852, section 'Study approval'), checked verbatim on 2026-11-28.

## How to cite

Cite the Dryad record (doi:10.5061/dryad.2v6wwpzz0) and the PNAS paper, doi:10.1073/pnas.2408871121.
