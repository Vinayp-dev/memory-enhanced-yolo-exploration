# M-YOLO: Memory-Augmented YOLO for Robust Object Detection

A computer-vision project exploring the use of compact temporal feature memory alongside YOLO-based object detection.

## Overview

Conventional object detectors make predictions from the current frame. M-YOLO explores whether information retained from recent observations can provide useful context in challenging conditions such as partial occlusion, motion blur, low frame rates, and temporary object disappearance.

The project report, **“Seeing Beyond the Frame: Memory-Augmented YOLO for Robust Real-Time Object Detection,”** describes a memory-augmented detection approach that stores compact feature representations and retrieves relevant context without requiring object-ID assignment or trajectory modelling.

## Project workflow in the notebook

The current notebook contains the following stages:

1. **Dataset preparation:** Downloads the VisDrone2019-DET training and validation datasets.
2. **Annotation conversion:** Cleans annotations, filters valid samples, converts bounding boxes to YOLO format, and prepares a 2,000-image training subset.
3. **Baseline training:** Trains a YOLOv8n detector using the prepared VisDrone subset.
4. **Feature extraction:** Uses a hook to capture an intermediate neck feature map and projects it into a compact embedding.
5. **Temporal memory prototype:** Maintains a bounded memory queue, retrieves the top-k most similar stored embeddings, and combines the retrieved representation with the current embedding.
6. **Evaluation and visualization:** Evaluates the YOLO baseline and compares inference timing and visual predictions for the baseline and the M-YOLO prototype.

## Memory module

The notebook defines the following components:

- `TemporalMemory`: stores detached feature embeddings in a fixed-capacity queue.
- `NeckHook`: captures an intermediate feature map from the YOLO model.
- `FeatureProjector`: maps the captured feature map to a compact embedding using a 1×1 convolution and global average pooling.
- `MemoryFusion`: concatenates the current embedding with the retrieved memory representation and projects the result.

## Important implementation note

The current notebook is a **prototype**, not yet a fully integrated memory-augmented detector. The fused embedding is computed and the memory is updated, but the fused representation is not fed back into the YOLO detection head. The notebook's returned detections therefore remain the original YOLO predictions.

For that reason, this repository does not claim that the current implementation improves detection accuracy or robustness over the baseline. The report's proposed architecture and any reported experimental findings should be treated separately from what the notebook currently demonstrates.

## Technology

- Python
- PyTorch
- Ultralytics YOLOv8
- OpenCV / PIL-based image handling
- NumPy

## Running the notebook

The notebook was prepared for a Google Colab-style environment and uses paths under `/content`.

1. Open `Major/Major.ipynb` in Google Colab.
2. Run the dataset download and preparation cells.
3. Train the YOLOv8n baseline.
4. Run the feature extraction, memory prototype, evaluation, and visualization cells in order.

A CUDA-enabled runtime is expected by the training and inference configuration. Dataset downloads, training time, and results depend on the runtime and available GPU.

## Repository contents

```text
.
└── Major/
    └── Major.ipynb
```

The notebook downloads the VisDrone data when run; the dataset itself is not included in this repository.

## Contributors

- Purilla Vinay
- Gavara Sarath

**Department:** Artificial Intelligence and Data Science  
**Institution:** Velagapudi Ramakrishna Siddhartha Engineering College

## Future work

- Connect the memory-fused representation to the detector's prediction pathway.
- Evaluate the integrated model against the YOLO baseline using consistent validation settings.
- Report reproducible accuracy, latency, and robustness measurements.
- Document the runtime environment, dependencies, and trained weights.

## License

No license has been specified yet.
