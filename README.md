# 3D Human Pose Estimation from mmWave Radar

Predicting the 3D positions of 17 body joints from sparse, noisy millimetre-wave radar point clouds, with no camera. Built in PyTorch.

<p align="center"><img src="docs/radar_and_pose.png" width="750" alt="Radar points over ground-truth skeletons"></p>

*The input (coloured dots) and the target skeletons (black): a few dozen points per frame, mostly on whatever is moving.*

## Results

Test subject held out from both training and model selection. Mean ± standard deviation over three random seeds.

| Model | MAE (cm) | RMSE (cm) | Parameters |
|---|---|---|---|
| Always predict the average pose | 8.66 | 13.19 | – |
| Baseline: 5 merged frames + CNN | 6.07 ± 0.09 | 12.45 ± 2.96 | 5.34 M |
| **CNN + LSTM, 13 frames** | **5.37 ± 0.04** | **7.50 ± 0.12** | **1.07 M** |

MAE and RMSE are computed per coordinate (x, y, z) over all joints and frames. This is not the same as MPJPE, the per-joint Euclidean distance.

- **12% lower MAE with a fifth of the parameters**, and every joint improves.
- **No extreme failures.** In two of three runs the baseline produced a few predictions that were metres off (worst 8.7 m).
- **The gain comes mostly from the longer time window, not the LSTM.** A plain CNN given the same 13 frames did about as well on validation (5.78 vs 5.70 cm).

## How it works

```mermaid
flowchart LR
    A[Radar frames] --> B[Align axes, crop, normalise]
    B --> C[Merge 5 frames] --> D[CNN] --> G[17 joints, xyz]
    B --> E[13 separate 8×8 grids] --> F[Shared CNN + LSTM] --> G
```

The upper path is the baseline, which follows the MARS architecture and loses the order of the frames. The lower path encodes each frame separately and reads them in time order. Both predict offsets from the average training pose.

## Engineering decisions

- **Checked the data against its documentation.** The intensity and Doppler columns were in the reverse of the documented order, and the radar's vertical axis was flipped relative to the poses.
- **Filtered noise by measurement.** A bounding box fitted on the training subjects raised the share of points near the body from 63% to 76%. Intensity thresholds and DBSCAN also removed points near the wrists.
- **Repeated every experiment.** Single runs varied by up to 0.6 cm, enough to reverse a ranking.
- **Ran a control for the main claim**, separating the effect of the LSTM from that of the longer window.
- **Traced the baseline's blow-ups** to unusually dense inputs filling grid cells that are almost always empty in training.

## Limitations

- Validation and testing use one subject each, and all data come from one room.
- Rare, low poses such as squats and picking things up are often missed.
- Wrists are the hardest joints (about 7.5 cm MAE).
- The model uses 0.6 s of future frames, so it is not causal.
- A 17-frame window later scored better on validation (5.55 cm). The final model was not changed, because that check came after the test evaluation.

![Predicted and true poses on an unseen person](docs/test_poses.png)

*Predictions (red) against ground truth (black) for a person the model never saw. Left: a frame with median error. Right: the three worst failures, chosen by rule.*

## Running it

```bash
pip install -r requirements.txt
jupyter lab coursework.ipynb
```

The dataset is [MM-Fi](https://ntu-aiot-lab.github.io/mm-fi) (the "mini" subset supplied with the course) and is not included here. It is expected in this layout:

```
DB_Coursework/
  S01/A01/ground_truth.npy
  S01/A01/mmWave/frame001.bin
  ...
```

Weights for the baseline and the final model are in `weights/`. The notebook trains any model whose weights are missing, so a first full run also trains the other 30 models used in the ablations. A CUDA GPU is recommended. Results were produced with Python 3.9 and PyTorch 2.8 on an RTX 3060.

## Repository

| Path | Contents |
|---|---|
| `coursework.ipynb` | The whole pipeline: data exploration, preprocessing, models, experiments and failure analysis, with saved outputs |
| `weights/` | Baseline and final model, three seeds each |
| `docs/` | Figures taken from the notebook |

## Context

Coursework for CS345 Sensor Networks and Mobile Data Communications, Department of Computer Science, University of Warwick.

## References

1. S. An and U. Y. Ogras, *MARS: mmWave-based Assistive Rehabilitation System for Smart Healthcare*, ACM TECS, 2021.
2. S. An and U. Y. Ogras, *Fast and Scalable Human Pose Estimation using mmWave Point Cloud*, DAC, 2022.
3. J. Yang et al., *MM-Fi: Multi-Modal Non-Intrusive 4D Human Dataset for Versatile Wireless Sensing*, NeurIPS, 2023.
