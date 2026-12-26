# Memory-Augmented YOLO (M-YOLO)

A research project exploring lightweight temporal memory for more robust real-time object detection.

## Overview

Conventional YOLO detectors process each frame independently. This project investigates a memory-augmented approach that stores compact object-level feature representations from recent frames and retrieves relevant context during inference.

The goal is to improve robustness in challenging visual conditions such as partial occlusion, motion blur and temporary loss of visibility, while retaining a single-frame detection workflow.

## Core idea

1. Extract visual features from the current frame with a YOLO-based detector.
2. Maintain a fixed-size memory bank of compact object-level feature embeddings from recent observations.
3. Retrieve relevant historical context using an attention-based mechanism.
4. Fuse the retrieved context with current-frame features to support detection.

The proposed design is intended to use temporal context without introducing object identity assignment, trajectory modelling or full sequence-level inference.

## Research focus

- Memory-augmented object detection
- Temporal context retrieval
- Attention-based feature fusion
- Occlusion-robust perception
- Real-time computer vision for robotics and embedded systems

## Project report

The accompanying academic report is titled **“Seeing Beyond the Frame: Memory-Augmented YOLO for Robust Real-Time Object Detection.”**

**Contributors**
- Purilla Vinay
- Gavara Sarath

**Department:** Artificial Intelligence and Data Science  
**Institution:** Velagapudi Ramakrishna Siddhartha Engineering College  
**Guide:** Dr. Ch. Anuradha

## Current status

This repository is currently being prepared for the project implementation and supporting artifacts. The report describes the proposed architecture and evaluation; reproducible code, trained weights, dataset links and benchmark scripts should be added here as they are made available.

## Suggested repository structure

```text
.
├── configs/             # Experiment and model configurations
├── data/                # Dataset instructions (not raw datasets)
├── models/              # Detector and memory-module code
├── scripts/             # Training and evaluation entry points
├── tests/               # Unit and integration tests
├── results/             # Reproducible metrics and plots
├── requirements.txt
└── README.md
```

## Reproducibility

No installation or benchmark command is documented yet because the implementation files and environment configuration have not been added to this repository. Results should be reported with dataset versions, evaluation splits, hardware details and exact commands once the experiments are reproducible.

## License

A license has not yet been specified. Until one is added, reuse and redistribution are not granted by default.
