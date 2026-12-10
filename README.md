# Personalized-MSK-Models

**Joint Model Personalization vs. linear scaling of OpenSim musculoskeletal models in stroke survivors and matched controls**

This repository contains the data-processing scripts, configuration files and per-participant models used to compare two ways of individualizing the full-body **RCNL2025** OpenSim model:

1. **Linear scaling** with the OpenSim Scale tool, and
2. **Joint Model Personalization (JMP)** with the [NMSM Pipeline](https://nmsm.rice.edu/) v1.5.3, applied on top of the scaled model with an identical 8-step configuration for every participant.

The models were built for **12 stroke survivors and 12 age- and sex-matched able-bodied controls** from a public gait dataset, and evaluated in terms of marker-tracking error, joint kinematics (including agreement with Plug-in Gait) and joint kinetics.

> L. Plaza, A. Chavarrías, S. Guerrero, P. Lanillos and D. Rodriguez-Cianca, *"Joint Model Personalization vs Linear Scaling in Musculoskeletal Models: Effects on Gait Kinematics and Kinetics in Stroke Survivors and Matched Controls"*, submitted to the IEEE International Conference on Rehabilitation Robotics (ICORR), 2027.

---

## Contents

- [Participants and data source](#participants-and-data-source)
- [Repository structure](#repository-structure)
- [Processing pipeline](#processing-pipeline)
- [JMP configuration](#jmp-configuration)
- [Outputs per participant](#outputs-per-participant)
- [Software requirements](#software-requirements)
- [Reproducing the models](#reproducing-the-models)
- [Citation](#citation)
- [Acknowledgments](#acknowledgments)

---

## Participants and data source

All motion-capture data come from the public dataset by Van Criekinge et al. (2023):

> T. Van Criekinge, W. Saeys, S. Truijen, L. Vereeck, L. H. Sloot and A. Hallemans, "A full-body motion capture gait dataset of 138 able-bodied adults across the life span and 50 stroke survivors," *Scientific Data*, vol. 10, 852, 2023. [doi:10.1038/s41597-023-02767-y](https://doi.org/10.1038/s41597-023-02767-y) — data on [figshare](https://springernature.figshare.com/collections/A_full-body_motion_capture_gait_dataset_of_138_able-bodied_adults_across_the_life_span_and_50_stroke_survivors/6503791/1).

The C3D files included here are copies of the original recordings, redistributed under the terms of that dataset; please cite the original publication if you use them.

Stroke survivors were stratified by Functional Ambulation Category (FAC 2, 3 and 4–5; *n* = 4 each), balancing sex and lesion type, and each was matched to the able-bodied control of the same sex and closest age:

| Stroke survivor | Lesion side | Matched control |
|---|---|---|
| TVC04 | R | SUBJ24 |
| TVC09 | R | SUBJ10 |
| TVC12 | L | SUBJ32 |
| TVC16 | R | SUBJ59 |
| TVC20 | L | SUBJ89 |
| TVC26 | L | SUBJ26 |
| TVC32 | R | SUBJ62 |
| TVC36 | R | SUBJ94 |
| TVC39 | L | SUBJ36 |
| TVC41 | L | SUBJ63 |
| TVC58 | R | SUBJ51 |
| TVC60 | L | SUBJ82 |

The paretic limb is contralateral to the lesion. Subject IDs (`TVCxx` = stroke survivors, `SUBJxx` = able-bodied adults) are those of the original dataset.

---

## Repository structure

```
Personalized-MSK-Models/
├── 1_Preprocessing_for_JMP/
│   ├── 1_Scaled_model_(.osim)/
│   │   ├── 1_C3D_to_TRC/          C3D -> TRC conversion
│   │   │   ├── C3D_to_TRC_RCNL2025_forceSacral.m
│   │   │   ├── RCNL2025.osim      generic model
│   │   │   └── <subject>/         original .c3d files + converted static and walking .trc
│   │   ├── 2_Scaling/<subject>/   scaling setup (.xml), static .trc and <subject>_scaled.osim
│   │   └── 3_Clamp_angles/        ROM limits imposed on the scaled models
│   │       ├── fixClampedOsim.m, ApplyClampedFixAll.m
│   │       └── Able-bodied/<subject>/, Stroke/<subject>/
│   ├── 2_IK_(.mot)/               inverse kinematics of every walking trial
│   │   ├── generate_gait_trim_windows.py   trim windows (first -> last foot strike)
│   │   ├── select_best_trial.py            selection of the trial used for JMP
│   │   ├── Able-bodied/, Stroke/           IK template, setup generator and batch scripts
│   │   └── Able-bodied_IK_out/, Stroke_IK_out/<subject>/Walk_n/   IK results (.mot, marker errors)
│   └── 3_JMP_settings_(.xml)/<subject>/Walk_n/   the 8 JMP settings files per participant
└── 2_JMP/<subject>/Walk_n/        JMP run and results for the selected trial
    ├── <subject>_scaled.osim       input model (scaled + clamped)
    ├── <subject>_Walk_n_IK.mot     its IK solution
    ├── *_walk_RCNL2025.trc         marker trajectories of the selected trial
    ├── <subject>_n_JMP_0[1-8]_*.xml    JMP settings, steps 1-8
    ├── <subject>_n_Step1_JMP.m     runs the 8 JMP steps in sequence
    ├── <subject>_n_Step2_STO_PLOTS.m   post-processing: error files and plots
    └── <subject>_n_JMP_results/    personalized models and error summaries
```

`Walk_n` is the walking trial selected for personalization for each participant (e.g. `TVC04/Walk_3`).

---

## Processing pipeline

| Step | Folder | Tool | What it does |
|---|---|---|---|
| 1. C3D → TRC | `1_Scaled_model_(.osim)/1_C3D_to_TRC` | MATLAB + OpenSim API | Maps Plug-in Gait markers to RCNL2025 virtual markers and transforms them to the OpenSim frame. Stroke recordings use the midpoint of both posterior superior iliac spine markers as sacral marker (25 markers in controls, 27 in stroke survivors). |
| 2. Linear scaling | `1_Scaled_model_(.osim)/2_Scaling` | OpenSim 4.5 Scale tool | Scales RCNL2025 over a stable interval of the static trial from marker-pair distances (pelvis, torso and bilateral femur, tibia, foot, humerus and radius) and body mass, then adjusts the virtual markers to the static pose. |
| 3. ROM limits | `1_Scaled_model_(.osim)/3_Clamp_angles` | MATLAB | Sets `clamped = true` on the hip, ankle and subtalar coordinates of each scaled model so that IK cannot produce non-physiological angles. |
| 4. Trim windows | `2_IK_(.mot)/generate_gait_trim_windows.py` | Python (`ezc3d`) | Reads the foot-strike events of each walking C3D, corrects the C3D → TRC time offset and writes the trim window (first to last foot strike) of every trial. |
| 5. Inverse kinematics | `2_IK_(.mot)/Able-bodied`, `Stroke` | MATLAB + OpenSim API | Runs IK on every walking trial within its trim window, with the group-specific marker weights of `IK_xml_template.xml`. |
| 6. Trial selection | `2_IK_(.mot)/select_best_trial.py` | Python | Excludes trials with fewer than four foot strikes, < 3° of motion in any hip, ankle or subtalar coordinate, or (controls only) marked left–right asymmetry, and selects the remaining trial with the lowest RMS marker error. |
| 7. JMP | `2_JMP/<subject>/Walk_n` | MATLAB + NMSM Pipeline v1.5.3 | Personalizes joint geometry, segment scaling and marker positions in 8 sequential steps (below). `Step2_STO_PLOTS.m` computes marker errors before and after each step. |

---

## JMP configuration

The same 8-step configuration was applied to all 24 participants: from proximal to distal, first in the lower limbs (steps 1–4) and then in the upper body (steps 5–8). In each step, the listed joints are personalized together with the scaling and marker positions of the listed bodies. A marker is considered adequately tracked when its error is below 5 mm.

| Step | Settings file | Joints personalized | Bodies (scaled) | Bounds (translation / rotation) |
|---|---|---|---|---|
| 1 | `JMP_01_pelvis_thigh_marker_adjustment` | hip | pelvis, femur (calcaneus markers) | ±0.02 m / ±0.30 rad |
| 2 | `JMP_02_knee_ankle_joint_personalization` | knee axes | tibia | — / ±0.30 rad |
| 3 | `JMP_03_lower_limb_body_marker_personalization` | hip (refinement) | femur, tibia (calcaneus markers) | ±0.01 m / ±0.15 rad |
| 4 | `JMP_04_ankle_axis_personalization` | ankle axes | — | — / ±0.25 rad |
| 5 | `JMP_05_torso_marker_adjustment` | back | torso | ±0.02 m / ±0.30 rad |
| 6 | `JMP_06_shoulder_elbow_joint_personalization` | shoulder (acromial) | humerus | — / ±0.30 rad |
| 7 | `JMP_07_upper_limb_body_marker_personalization` | back (refinement) | torso, humerus, radius | ±0.01 m / ±0.15 rad |
| 8 | `JMP_08_wrist_axis_personalization` | elbow, radioulnar, wrist axes | — | — / ±0.25 rad |

Each step uses the output model of the previous one. The final personalized model is `<subject>_n_NMSM_JMP_08_wrist_axis_FINAL.osim`.

---

## Outputs per participant

Inside `2_JMP/<subject>/Walk_n/<subject>_n_JMP_results/`:

| File / folder | Content |
|---|---|
| `<subject>_n_NMSM_JMP_01_…osim` … `_07_…osim` | Intermediate models after each step |
| `<subject>_n_NMSM_JMP_08_wrist_axis_FINAL.osim` | **Final personalized model** |
| `<subject>_n_STO_and_Plots_ONLY/` | Per-step marker errors (`.sto`), `JMP_global_step_error_summary.csv`, `JMP_marker_error_summary.csv`, plots and `global_comparison/global_summary_table.csv` (scaled vs. final model) |
| `JMP_runner_logs/` | Optimizer logs of each step |

The scaled model to compare against is `2_JMP/<subject>/Walk_n/<subject>_scaled.osim`.

---

## Software requirements

- [OpenSim](https://opensim.stanford.edu/) 4.5 (GUI and MATLAB API)
- MATLAB (R2025b was used)
- [NMSM Pipeline](https://nmsm.rice.edu/) v1.5.3 (`nmsm-core`)
- Python 3 with `numpy` and [`ezc3d`](https://github.com/pyomeca/ezc3d) (`pip install numpy ezc3d`)

---

## Reproducing the models

1. **Paths.** The MATLAB scripts contain absolute Windows paths of the original machine (e.g. `C:\Users\...\TFG\...` and the location of the NMSM `Project.prj`). Edit the paths in the *USER SETTINGS* / *Rutas* block at the top of each script before running it.
2. **Preprocessing.** Run, in order: `C3D_to_TRC_RCNL2025_forceSacral.m` → OpenSim scaling with each `<subject>_scaling_xml.xml` → `ApplyClampedFixAll.m` → `generate_gait_trim_windows.py` → `Batch_Able_IK_xml.m` / `Batch_Stroke_IK_xml.m` → `select_best_trial.py`.
3. **JMP.** In `2_JMP/<subject>/Walk_n/`, run `<subject>_n_Step1_JMP.m` (opens the NMSM project and runs steps 1–8; this takes several hours per participant), then `<subject>_n_Step2_STO_PLOTS.m` to generate the error files and plots.

The repository already contains all intermediate and final results, so steps 1–3 are only needed to regenerate them.

---

## Citation

If you use these models or scripts, please cite the paper above (citation details will be added upon publication), the original dataset (Van Criekinge et al., 2023) and the NMSM Pipeline:

> C. V. Hammond *et al.*, "The Neuromusculoskeletal Modeling Pipeline: MATLAB-based model personalization and treatment optimization functionality for OpenSim," *Journal of NeuroEngineering and Rehabilitation*, vol. 22, 112, 2025.

---

## Acknowledgments

This work was carried out at the Neuro AI & Robotics (NAIR) group, Centro de Neurociencias Cajal (CSIC), Madrid, in collaboration with Universidad Carlos III de Madrid. It has been partially supported by the DeepSelf project, Deutsche Forschungsgemeinschaft (DFG) under the Priority Programme "The Active Self" (SPP 2134), grant number 467045002. D. Rodriguez-Cianca was funded by the Momentum program of the Spanish National Research Council (CSIC).
