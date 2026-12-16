
# AnchorDepth Dataset

This repository provides access information for the dataset used in **AnchorDepth: Fast Metric Depth Estimation with Anchors for Drones (IROS'26)**.

AnchorDepth studies fast and reliable metric depth estimation for drones operating in real-world outdoor environments, where camera positions, altitudes, viewing angles, and observed objects continuously change during flight. The dataset supports research on metric depth estimation, temporal depth consistency, and vision-based spatial understanding for autonomous drones.

## Flight Scenarios

The dataset contains real-world aerial videos collected across three representative drone flight scenarios:

- **Along the Street (A):** The drone flies along residential streets, observing diverse stationary objects, including houses, trees, and other roadside structures.

- **Toward a Building (T):** The drone approaches a building, capturing changes in object appearance and scale as the distance between the drone and the building decreases.

- **Vertical Descent (D):** The drone descends vertically, capturing aerial views at progressively lower altitudes.

![Representative flight scenarios](assets/flight_scenarios.png)

## Dataset Organization

Videos are categorized by their flight scenarios, indicated by the corresponding identifiers in their filenames.

| Identifier | Flight Scenario |
|------------|-----------------|
| A | Along the Street |
| T | Toward a Building |
| D | Vertical Descent |

## Method Overview

AnchorDepth exploits the geometric properties of stationary objects, referred to as geometric anchors, and drone motion to recover metric depth from relative depth predictions. By leveraging changes in the apparent sizes of anchors across successive observations, AnchorDepth enables fast and temporally consistent metric depth estimation without reconstructing the entire 3D scene.

![AnchorDepth overview](assets/anchordepth_overview.png)

## Dataset Access

The full dataset is available through the following link:

[Download the AnchorDepth Dataset](https://airlab.cs.purdue.edu/datasets#:~:text=metric%20depth%20estimation.-,Download,-More%20information)

## Citation

If you use this dataset in your research, please cite:

```bibtex
@inproceedings{xia2026anchordepth,
  author = {Shengqing Xia and Jiaxin Du and Chunyi Peng},
  title = {{AnchorDepth: Fast Metric Depth Estimation with Anchors for Drones}},
  booktitle = {IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year = {2026}
}
```
