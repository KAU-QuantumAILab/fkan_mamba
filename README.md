# FKANMamba: FastKAN-Enhanced State Space Learning for Spectral-Spatial Hyperspectral Image Classification

This repository contains the source code and experimental results associated with the paper:

> **FKANMamba: FastKAN-Enhanced State Space Learning for Spectral-Spatial Hyperspectral Image Classification**, submitted to IEEE Access.

## Repository Structure

```text
├── ablation/          # Ablation study results
├── efficiency/        # Computational efficiency results
├── original_viz/      # Classification visualizations
├── results/           # Comparative classification results
├── main.py            # Original random-pixel evaluation
├── main_disjoint.py   # Spatially disjoint evaluation
├── dff_ws.sh          # Experimental runner
├── utils.py           # Utility functions
├── req.txt            # Environment requirements
└── README.md
```

## Downloading the Datasets

Download the hyperspectral datasets from their original providers:

- **WHU-Hi datasets (HanChuan and HongHu):** [Wuhan University](https://rsidea.whu.edu.cn/resource_WHUHi_sharing.htm)
- **Qingdao UAV-borne hyperspectral datasets (Tangdaowan, Pingan, and Qingyun):** [IEEE GRSS](https://eod-grss-ieee.com/dataset-detail/WUpwZEd5Ukd0Tk5PZ0pmajRYTWJoUT09)

| Identifier | Dataset |
|---|---|
| HC | WHU-Hi-HanChuan |
| HH | WHU-Hi-HongHu |
| TH | QUH-Tangdaowan |
| PI | QUH-Pingan |
| QUH | QUH-Qingyun |

Place the downloaded MATLAB files in the dataset directory specified in the corresponding Python script.

## Environment Setup

The implementation uses Python 3.10 and TensorFlow 2.15.1. Refer to `req.txt` for the required dependencies.

## Running FKANMamba

Clone the repository:

```bash
git clone https://github.com/KAU-QuantumAILab/fkan_mamba_access.git
cd fkan_mamba_access
```

### Original Random-Pixel Evaluation

```bash
python main.py --dataset HC --window_size 12 \
    --number_of_bands 15 --batch_size 56 --epochs 50 \
    --train_ratio 0.50 --validation_ratio 0.50 --test_ratio 0.90
```

### Spatially Disjoint Evaluation

```bash
python main_disjoint.py --dataset HC --window_size 12 \
    --number_of_bands 15 --batch_size 56 --epochs 50 \
    --block_size 32 --seed 42 --split_seed 42 \
    --train_ratio 0.50 --validation_ratio 0.50 --test_ratio 0.90 \
    --deterministic --prediction_map none
```

The spatially disjoint experiments use five seeds: `42`, `123`, `777`, `2024`, and `3407`.

## Comparative Results

The [results/](results/) directory contains classification performance, class-wise reports, spatial partitions, and computational results for the evaluated methods across five benchmark datasets.

## Ablation Studies

The [ablation/](ablation/) directory contains experimental results for:

- Feature Enhancement Block (FEB).
- FastKAN Spectral-Spatial Attention (FSSA).
- Controlled FastKAN transformation replacements.

## Computational Efficiency

The [efficiency/](efficiency/) directory contains computational efficiency results, including parameter counts, FLOPs, execution times, inference latency, and GPU memory measurements.

## Classification Visualizations

The [original_viz/](original_viz/) directory contains classification visualizations for the benchmark datasets.

## Citation

If you use this implementation in your research, please cite the accompanying FKANMamba paper. Publication details will be updated upon acceptance.