# NLP HW3 – Option-Order Sensitivity in Multiple-Choice Question Answering

## Project Overview

This replication study investigates option-order sensitivity in Qwen2.5-3B-Instruct using controlled answer rotations on the ARC-Challenge benchmark.

## Experimental Setup

- Model: Qwen/Qwen2.5-3B-Instruct
- Dataset: ARC-Challenge (test split)
- Dataset license: CC BY-SA 4.0
- Number of questions: 200
- Rotations per question: 4
- Total predictions: 800
- Random seed: 4057
- GPU: NVIDIA Tesla T4
- Fine-tuning: None

## Repository Contents

- `NLP3_revised-2.ipynb`: Complete HW2 and HW3 experimental code.
- `hw3_export(1).zip`: Predictions, statistical results, figures, additional analyses and environment information.
- `requirements.txt`: Pinned package versions.
- `README.md`: Project documentation and execution instructions.

## How to Run

1. Download `NLP3_revised-2.ipynb`.
2. Open Google Colab.
3. Upload the notebook.
4. Select Runtime → Change runtime type → T4 GPU.
5. Select Runtime → Run all.
6. Download the generated `hw3_export.zip`.

The notebook includes dependency installation, dataset preparation, model inference, statistical testing, additional HW3 analyses and result export.

## HW3 Improvements

Following reviewer feedback, HW3 introduces:

- Predicted-letter distribution analysis.
- Fixed-position versus fixed-distractor analysis.
- Logit-margin stratification.
- Held-out label-offset calibration.
- Improved reproducibility documentation.

## Experimental Results

| Metric | Result |
|---|---:|
| Position A accuracy | 75.5% |
| Position B accuracy | 84.0% |
| Position C accuracy | 78.0% |
| Position D accuracy | 76.0% |
| Average accuracy | 78.38% |
| Original-order accuracy | 78.5% |
| Unstable questions | 21.5% |
| Permutation-test p-value | 0.0029 |

The lowest logit-margin quartile exhibits 52% instability, compared with 2% in the highest quartile. The held-out label-offset calibration improves accuracy by 0.5 percentage points but does not reduce instability.

## Reproducibility

The exported results contain raw predictions, statistical summaries, additional analysis outputs, environment information and a complete pip freeze.

## Limitations

The experiment uses a single model, benchmark and prompt template. Answer-letter identity and physical answer position remain confounded. Consequently, the study demonstrates option-order sensitivity rather than independently measuring model knowledge.

## Academic Context

Hanyang University

CSE4057 – Natural Language Processing

Homework 3 – December 2026

Author: Sara Zda-Ali
