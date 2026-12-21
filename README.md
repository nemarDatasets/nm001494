[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001494-blue)](https://doi.org/10.82901/nemar.nm001494)

# Lights and jolts on the SNARC effect: A combined tDCS-fNIRS study

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF 1.1) conversion of the `45`-participant (`90` SNIRF runs, `48` `NIRSCWAMPLITUDE` channels per run at `10.0 Hz`, `51.2540` hours) combined tDCS-fNIRS crossover dataset from `https://osf.io/n5jx3/` (`CC-BY-4.0`), accompanying *Cortex* (`https://doi.org/10.1016/j.cortex.2025.01.009`).

## Sessions and Stimulation Conditions

Each participant completed two crossover fNIRS sessions (`ses-1`, `ses-2`), corresponding to `Session1` and `Session2` in the upstream OSF unblinding table `04 Stimulation Conditions/UNBLIND.csv` (in OSF `n5jx3`). The session-level stimulation condition (`tdcs_condition`: `Cathodal` or `Sham`) is recorded for every participant in `sub-XX/sub-XX_sessions.tsv` and documented in `sessions.json`.

## Task and Event Label Interpretation

The BIDS `task-unknown` entity is retained from the initial conversion for filename stability; the recorded paradigm is the magnitude-classification task (digits 1–4 and 6–9 judged relative to 5) implemented in OSF `06 Task/MJ_Task_fNIRS.psyexp` (in OSF `n5jx3`), which evaluates both the Spatial-Numerical Association of Response Codes (SNARC) effect and the Numerical Distance Effect (NDE).

The upstream OSF directory `nirs & snirf files/` provides two SNIRF archives (`SNARC, nirs, snirf.zip` and `NDE, nirs, snirf.zip`) that group the same underlying PsychoPy serial triggers (`A`: congruent-far, `B`: congruent-close, `C`: incongruent-far, `D`: incongruent-close, `E`: error, `F`: rest) into numeric stim indices (`1`–`6`) without text labels. Full level definitions and explicitly retained uncertainties are documented in `task-unknown_events.json`:

- **`snarc_condition_1` / `snarc_condition_2`:** SNARC-congruent (`{A, B}`) and SNARC-incongruent (`{C, D}`) trials, respectively, verified against the participant-parity counterbalancing in `MJ_Task_fNIRS.psyexp` (even participants perform congruent first; odd participants perform incongruent first).
- **`nde_condition_3` / `nde_condition_4`:** The two orthogonal NDE trial conditions (close to 5 `{3,4,6,7}` vs. far from 5 `{1,2,8,9}`), crossing orthogonally with `snarc_condition_1` and `snarc_condition_2`. Because the upstream SNIRF files store numeric indices without text labels, which of `nde_condition_3` vs. `nde_condition_4` is close vs. far is not established by the original files alone.
- **`nde_condition_5` & `snarc_condition_5`:** Co-occurring 1-to-1 (~8–9/run); corresponds to PsychoPy error trigger `E` (numeric index `5` only in upstream SNIRF).
- **`nde_condition_6` & `snarc_condition_6`:** Co-occurring 1-to-1 (once near recording start); corresponds to PsychoPy rest trigger `F` (numeric index `6` only in upstream SNIRF).
- **`nde_condition_1` / `snarc_condition_3` and `nde_condition_2` / `snarc_condition_4`:** Single early-run markers (~10 s into each run, ~270 s before main trials); exact semantic meanings are not established in the upstream SNIRF files or PsychoPy task script.
- Four of the 90 runs contain only `nde_condition_*` markers (no `snarc_condition_*` markers), reflecting the upstream archives.

## Citation

- **Upstream source (`SourceDatasets`):** https://osf.io/n5jx3/
- **Associated publication:** `https://doi.org/10.1016/j.cortex.2025.01.009`

## Licence and ethics status (2026-12-06)

- **Licence recorded for this deposit:** `CC-BY-4.0` (Distributed under CC-BY-4.0 matching OSF repository osf.io/n5jx3. See `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"Local Ethical committee, University of Tübingen (ID of approval: 577/2018BO2)"`.

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: dataset overview, session unblinding, task/event mapping, citation, ethics, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: official CC-BY-4.0 license text.
- `participants.tsv` / `participants.json`: participant list (45 participants).
- `sessions.json` and `task-unknown_events.json`: session stimulation condition and event marker definitions.
- `sub-*/ses-{1,2}/nirs/`: 90 continuous fNIRS SNIRF recordings (48 NIRS channels, 10 Hz) with BIDS sidecars, channel tables, and event tables.
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary.
