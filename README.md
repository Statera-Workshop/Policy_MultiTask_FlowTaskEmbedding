# Policy_MultiTask_FlowTaskEmbedding

**Phase 2 item `MultiTaskPolicy` - S-verification (works + converges on simple data) on LeRobot PushT + ALOHA sim insertion (low-dimensional)**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| MultiTaskPolicy | M08 control.action_policy | imitation | from_scratch | pass | 0.849 mean over 12 seeds (range 0.826 - 0.871) |

## Method

One rectified-flow chunk policy for two tasks: observations and actions zero-padded to the larger size, a learned 32-d task embedding, equal batches per task, the loss masked to each task's action dimensions. Value = the lower of the two per-task chunk skills (1 - MSE / MSE of the mean chunk) with the mean of 8 samples as point prediction. With xarm_lift_medium as the second task (v1, v2) the state does not predict its noisy actions and the skill stays below zero (-0.05 to -0.07 with 8 samples), so v3 uses human ALOHA demonstrations.

Paper: multi-task imitation with task conditioning; Lipman et al., Flow Matching (arXiv:2210.02747)

## Results (lerobot/pusht_keypoints and lerobot/aloha_sim_insertion_human, 90 / 10 episode split each)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| w3v3_multitask | 777 | pass | min_task_skill | 0.868 | 0.457 -> 0.187 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s778 | 778 | pass | min_task_skill | 0.853 | 0.459 -> 0.185 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s779 | 779 | pass | min_task_skill | 0.870 | 0.457 -> 0.182 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s780 | 780 | pass | min_task_skill | 0.830 | 0.455 -> 0.191 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s781 | 781 | pass | min_task_skill | 0.830 | 0.454 -> 0.184 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s782 | 782 | pass | min_task_skill | 0.844 | 0.464 -> 0.188 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s783 | 783 | pass | min_task_skill | 0.860 | 0.457 -> 0.187 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s784 | 784 | pass | min_task_skill | 0.861 | 0.461 -> 0.185 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s785 | 785 | pass | min_task_skill | 0.871 | 0.454 -> 0.185 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s786 | 786 | pass | min_task_skill | 0.826 | 0.456 -> 0.187 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s787 | 787 | pass | min_task_skill | 0.832 | 0.457 -> 0.188 | 0.12 | steps=200000, peak_vram_gb=0.120 |
| w3v3_multitask_s788 | 788 | pass | min_task_skill | 0.847 | 0.458 -> 0.183 | 0.12 | steps=200000, peak_vram_gb=0.120 |

Reference - v2: PushT + xarm_lift_medium, mean of 8 samples:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| w3v2_multitask | 777 | fail(below_min) | min_task_skill | -0.066 | 1.103 -> 0.873 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3v2_multitask_s778 | 778 | fail(below_min) | min_task_skill | -0.052 | 1.102 -> 0.873 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3v2_multitask_s779 | 779 | fail(below_min) | min_task_skill | -0.061 | 1.103 -> 0.874 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3v2_multitask_s780 | 780 | fail(below_min) | min_task_skill | -0.072 | 1.099 -> 0.872 | 0.12 | steps=200000, peak_vram_gb=0.060 |

Reference - v1: PushT + xarm_lift_medium, 1 sample:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| w3_multitask | 777 | fail(below_min) | min_task_skill | -0.683 | 1.103 -> 0.873 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3_multitask_s778 | 778 | fail(below_min) | min_task_skill | -0.628 | 1.102 -> 0.873 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3_multitask_s779 | 779 | fail(below_min) | min_task_skill | -0.679 | 1.103 -> 0.874 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3_multitask_s780 | 780 | fail(below_min) | min_task_skill | -0.694 | 1.099 -> 0.872 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3_multitask_s781 | 781 | fail(below_min) | min_task_skill | -0.061 | 1.105 -> 0.871 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3_multitask_s782 | 782 | fail(below_min) | min_task_skill | -0.077 | 1.107 -> 0.874 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3_multitask_s783 | 783 | fail(below_min) | min_task_skill | -0.061 | 1.103 -> 0.874 | 0.12 | steps=200000, peak_vram_gb=0.060 |
| w3_multitask_s784 | 784 | fail(below_min) | min_task_skill | -0.064 | 1.100 -> 0.871 | 0.12 | steps=200000, peak_vram_gb=0.060 |

## Known failures - challengers welcome

These runs of this repository did not pass the S rule. They are kept as they are: no tuning was done after the failure. The mean in the Status table uses the passing runs only, so read it together with this table. The verdict, the reason and the full logs (`results/<run>/result.json`, `loss.jsonl`) are published so that the failure can be checked.

| run | seed | S verdict | reason / value |
|---|---|---|---|
| w3v2_multitask | 777 | fail(below_min) | -0.0659 < 0.0 |
| w3v2_multitask_s778 | 778 | fail(below_min) | -0.0521 < 0.0 |
| w3v2_multitask_s779 | 779 | fail(below_min) | -0.0614 < 0.0 |
| w3v2_multitask_s780 | 780 | fail(below_min) | -0.0717 < 0.0 |
| w3_multitask | 777 | fail(below_min) | -0.683 < 0.0 |
| w3_multitask_s778 | 778 | fail(below_min) | -0.6277 < 0.0 |
| w3_multitask_s779 | 779 | fail(below_min) | -0.6788 < 0.0 |
| w3_multitask_s780 | 780 | fail(below_min) | -0.6936 < 0.0 |
| w3_multitask_s781 | 781 | fail(below_min) | -0.0609 < 0.0 |
| w3_multitask_s782 | 782 | fail(below_min) | -0.0771 < 0.0 |
| w3_multitask_s783 | 783 | fail(below_min) | -0.0611 < 0.0 |
| w3_multitask_s784 | 784 | fail(below_min) | -0.0639 < 0.0 |

**Looking for challengers.** If you can make this method converge or pass on the same data and budget - a fix, a better setting, a bug report in `code/` - please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files. The S rule above is the bar; a run that meets it will be added to this table with credit.

S verdict rule: completed; training loss of the last 10 % of the steps <= 0.8 x the first 10 % (1.05 for a fine-tune that starts from a converged model, 0.95-1.0 for adaptation); value >= the job's minimum (stored in `results/<run>/result.json`). `loss.jsonl` holds every step.

## Weights (Release v1.0)

| file | run | SHA-256 |
|---|---|---|
| w3v3_multitask_model.pth | w3v3_multitask | `eccda289f2c015129830dc61748cb79bf5d328694cdc5e2ef3f70dc12b8b0c9e` |

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code
python p2_w3.py --method multitask --name w3v3_multitask --minutes 40 --samples 8 --task2 lerobot/aloha_sim_insertion_human
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. The FL36 generator comes from the OD repository cloned above; the other data are named in the Results heading.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.
