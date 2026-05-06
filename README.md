# Pixels to Predictions SmolVLM QLoRA

This repository contains the training and post-training evaluation notebooks for a Deep Learning final project on the Kaggle Pixels to Predictions competition.

The project fine-tunes `HuggingFaceTB/SmolVLM-500M-Instruct` for multimodal science multiple-choice question answering under a 5M trainable-parameter limit. The final setup uses 4-bit quantization and LoRA adapters with 557,056 trainable parameters.

## Files

- `project_experiment_pipeline.ipynb`: Colab-ready notebook for data checks, QLoRA fine-tuning, checkpoint evaluation, and Kaggle submission generation.
- `post_training_report_runs.ipynb`: Colab-ready notebook for full validation, safe epoch-2 rerun logging, and report-ready summary outputs.

## Reported Result

The selected checkpoint is `epoch_3_step_0100`.

- Validation subset accuracy: `0.7400`
- Full validation accuracy: `0.7309`
- Kaggle public leaderboard accuracy: `0.79678`

## Notes

This repository intentionally does not include competition data, image files, generated submissions, checkpoints, or report artifacts. The notebooks assume the provided Kaggle data is available in the configured Google Drive project directory when run on Colab.
