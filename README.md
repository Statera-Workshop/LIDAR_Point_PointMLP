# LIDAR_Point_PointMLP

**PAI-SG Phase 11 `PointMLP` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| PointMLP | `perception.observed_attribute` | supervised | from_scratch, S budget | pass | 0.891 | 5 / 5 |

## Method

Residual MLPs with the geometric affine module.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Ma et al., Rethinking network design and local geometry in point cloud: A simple residual MLP framework, ICLR 2022

## Results

Data: KITTI Object, first 3,000 training frames: 512-point object crops (Car, Pedestrian, Cyclist, background box); every 5th frame is test.

Value: class-balanced accuracy over 4 classes (chance 0.25; minimum 0.35).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `li_pointmlp` | 0.891 | 0.250 | 0.350 | 0.608 -> 0.381 | pass |
| 778 | `li_pointmlp_s778` | 0.900 | 0.250 | 0.350 | 0.625 -> 0.379 | pass |
| 779 | `li_pointmlp_s779` | 0.865 | 0.250 | 0.350 | 0.612 -> 0.382 | pass |
| 780 | `li_pointmlp_s780` | 0.889 | 0.250 | 0.350 | 0.622 -> 0.381 | pass |
| 781 | `li_pointmlp_s781` | 0.902 | 0.250 | 0.350 | 0.626 -> 0.380 | pass |

All 5 finished seeds: mean 0.889, range 0.865 - 0.902 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1465172 |
| n_train | 10714 |
| n_test | 2765 |
| frames | 3000 |
| class_counts | [8685, 1539, 508, 2747] |
| confusion | [[1734, 2, 0, 28], [4, 300, 7, 18], [1, 8, 100, 14], [63, 9, 8, 469]] |
| train_min | 14.7 |
| peak_vram_gb | 2.39 |

</details>

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `li_pointmlp_model.pth` (5.9 MB), SHA-256 `af04df13225ab4a1d28ba6d0788e9c3ecda63a556276a1d3766c380721308f2e`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_lidar.py --model pointmlp --name li_pointmlp
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
