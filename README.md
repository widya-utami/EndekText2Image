# Endek Vision

Research project on AI-based analysis and generative modeling for traditional Balinese Endek textile motifs.

## Project Overview

Endek Vision supports research on traditional Balinese Endek motifs through dataset preparation, model experimentation, and image evaluation.

## Repository Structure

```text
endek-vision/
├── README.md
├── .gitignore
├── evaluation/
│   ├── baseline_manifest.csv
│   ├── lora_manifest.csv
│   ├── metrics_clip_similarity.csv
│   └── prompts.csv
├── experiments/
│   └── experiment_02/
│       ├── failed_run_01/
│       ├── lora_model/
│       ├── metadata/
│       ├── retry_01/
│       │   └── visualizations/
│       └── split/
└── generated/
```

## Experiments

### Experiment 2

Contains the main LoRA training records, dataset metadata, and data split information.

### Failed Run 01

Contains diagnostic information and training loss records from an unsuccessful training run.

### Retry 01

Contains records of an attempted model-training improvement that was unsuccessful. Its configuration, evaluation results, training records, and visual comparisons are retained for research documentation.

Retry 01 is not presented as the final model.

## Evaluation

The evaluation directory contains prompt records, baseline and LoRA manifests, and CLIP similarity metrics.

Additional evaluation records for Retry 01 are retained in its experiment directory.

## Generated Samples

The generated directory contains selected sample images from the research experiments.

## Reproducibility and Data Availability

This repository currently contains selected research artifacts and documentation. It is not yet a complete, standalone reproducible implementation.

Dataset redistribution and model-weight availability are subject to applicable licenses and permissions.

The repository does not include the full base model checkpoint or all training checkpoints.
