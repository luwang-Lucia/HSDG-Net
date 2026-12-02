# HSDG-Net

**A Hessian-Prior-Guided Sparse Directed Graph Network for SAR Ship-Wake Detection**

% [![Paper](https://img.shields.io/badge/Paper-Pattern%20Recognition%202026-0F6E56?style=flat-square)](https://doi.org/10.1016/j.patcog.2026.114294)
% [![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.patcog.2026.114294-185FA5?style=flat-square)](https://doi.org/10.1016/j.patcog.2026.114294)
% [![License](https://img.shields.io/badge/License-Apache%202.0-854F0B?style=flat-square)](LICENSE)



## Overview

Ship wakes in SAR imagery are long, thin and strongly directional, and they are routinely buried in sea clutter and speckle noise. HSDG-Net treats wake extraction as a structured graph problem:

- **Hessian prior** — supplies curvature information about ridge-like wake structures, giving the network a geometric prior instead of asking it to learn directionality from scratch.
- **Sparse directed graph** — models the wake as a sparse set of directed edges, which suppresses clutter responses that do not form a continuous track.

## Environment

Validated on:

- Ubuntu 20.04
- CUDA 12.4
- Python 3.9
- PyTorch 2.0.1 + cu118

## Training

```bash
python train.py --config configs/hsdgnet.yaml --data-root /path/to/dataset
```

## Evaluation

```bash
python eval.py --checkpoint checkpoints/hsdgnet.pth --data-root /path/to/dataset
```



## Contact

Lu Wang — Harbin Engineering University — wanglu2019@hrbeu.edu.cn
