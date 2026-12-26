[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001136-blue)](https://doi.org/10.82901/nemar.nm001136)

# EEG dataset for audio-visual fission and fusion illusions

## Overview

BIDS-EEG (`BIDS 1.10.0`, `DatasetType: raw`) conversion of the raw `24-bit` BioSemi `.bdf` recordings from **EEG dataset for audio-visual fission and fusion illusions** (`https://doi.org/10.7910/DVN/YD7PPU`, `https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/dvn/yd7ppu`, Harvard Dataverse `v1.0`, `CC0-1.0`), accompanying Noguchi (2022, *Psychophysiology*, `59`(8), `e14041`, `https://doi.org/10.1111/psyp.14041`).

- **Participants (`29` healthy adults, `sub-01` to `sub-29`):** `29` healthy adults (`18–42` years, `17` females; per Section 2.1 of Noguchi 2022, two noisy recordings were discarded and replaced upstream to maintain the power-calculated sample size `N = 29`), matching the `29` upstream files `S01.bdf`–`S29.bdf`.
- **Recordings and duration:** `29` continuous BioSemi `.bdf` recordings (`1` per participant, `2048.0 Hz`), totaling **`21.718056` hours**.

## Acquisition, task label key, and trigger mapping

- **Hardware (`2048.0 Hz`, Kobe University, `60 Hz` western Japan mains):** Recorded with a `32`-channel **BioSemi ActiveTwo** system (`BioSemi, Amsterdam, Netherlands`, electrodes `A1`–`A32` + digital `Status` channel, `CMS/DRL` active reference/ground) at `2048.0 Hz` with a `417.0 Hz` hardware low-pass filter (`0.0`–`417.0 Hz`).
- **Task label (`task-fissionfusion`):** Because the upstream filenames (`S01.bdf`–`S29.bdf`) encode only participant numbers, the BIDS task label `fissionfusion` is derived from the upstream Harvard Dataverse title (*"EEG dataset for audio-visual fission and fusion illusions"*) and Noguchi (2022, Section 2.2): participants fixated centrally while `0–2` peripheral white flashes (`12.5 deg` left or right, `50 ms` SOA) were paired with `0–2` auditory beeps (`4000 Hz`, `8 ms`, `50 ms` SOA), and reported the perceived number of flashes (`0`, `1`, or `2`) while ignoring beeps.
- **Trigger codes and `8.3 ms` stimulus offset (`readme_EEGdata.txt`):** Upstream `readme_EEGdata.txt` documents an **`8.3 ms` offset** from trigger onset to physical stimulus onset and defines `14` stimulus trial types (`15-bit` BioSemi `Status` words `32753`–`32766`, whose low-byte `bits 1–8` values in `*_events.tsv` are `241`–`254`, `1,566` trials each = `54` trials/condition x `29` participants; `240` and `255` are undocumented baseline/boundary transitions). All codes are documented in `task-fissionfusion_events.json`.
- **Header dates and repository scope:** All `29` BDF headers carry anonymized start dates (`01.01.85`) and `*_scans.tsv` records `acq_time = n/a`. All `29` BDF files (`S01.bdf`–`S29.bdf`) from Harvard Dataverse `v1.0` are included, and all information from the `569`-byte `readme_EEGdata.txt` file is incorporated into `task-fissionfusion_events.json` and this `README`.

## Events

The `*_events.tsv` files contain the `43,893` BioSemi `Status` trigger transitions (`bits 1–8`) read directly from the BDF `Status` channel, and `task-fissionfusion_events.json` maps every integer code to its exact condition from `readme_EEGdata.txt`.
<!-- enrich_events -->

Each recording has 33 BIDS channels (32 BioSemi EEG electrodes `A1`–`A32` plus the `Status` trigger channel).

An automated signal quality-control summary of the 29 recordings is in `derivatives/neuralreport/` (`report.html`, `summary.json`).

## Source, citation, licence, and ethics (`2026-12-06`)

- **Upstream dataset (`SourceDatasets`):** Yasuki Noguchi (2022). *EEG dataset for audio-visual fission and fusion illusions* (`Version 1.0`). Harvard Dataverse, `https://doi.org/10.7910/DVN/YD7PPU` (`https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/dvn/yd7ppu`).
- **Associated publication:** Noguchi, Y. (2022). *Psychophysiology*, `59`(8), `e14041` (`https://doi.org/10.1111/psyp.14041`).
- **Licence:** `CC0-1.0` (CC0 1.0 Universal Public Domain Dedication, matching Harvard Dataverse `v1.0`; see `LICENSE`).
- **Ethics statement:** Noguchi (2022, Section 2.1) states: *"The nature of the study was explained to each participant and informed consent was then obtained. All experiments conformed to the guidelines and regulations of the ethics committee at Kobe University, Japan."* Because the primary article states conformity with committee guidelines rather than an explicit committee approval decision, `EthicsApprovals` is omitted in `dataset_description.json`.
