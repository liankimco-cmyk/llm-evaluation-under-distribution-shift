# Same Model, Different Verdicts

### Representation Geometry and Measurement Reliability under Prompt-Induced Distribution Shift

An empirical investigation of how prompt-interface perturbations affect the relationship between internal representations, frozen linear readouts, and observable language model behavior.

## Overview

This project evaluates Qwen2.5-1.5B-Instruct on a balanced 16-class subset of BANKING77 across four controlled prompt conditions.

The experimental framework combines behavioral evaluation, layer-wise linear probing, linear Centered Kernel Alignment (CKA), diagnostic recovery experiments, and paired statistical inference.

## Experimental Setup

| Parameter | Specification |
|---|---|
| Model | Qwen2.5-1.5B-Instruct |
| Dataset | BANKING77 |
| Selected classes | 16 |
| Probe training samples | 640 |
| Evaluation samples | 320 |
| Prompt conditions | C0–C3 |
| Random seed | 42 |
| Bootstrap iterations | 5,000 |

## Key Findings

- **Evaluation-gap reversal:** Frozen-probe accuracy declined from 91.56% to 42.19% under structured-output perturbation, while behavioral accuracy changed from 59.06% to 55.94%.
- **Geometry–stability dissociation:** Linear CKA of 0.9772 coexisted with prediction stability of only 25.94%.
- **Diagnostic recovery:** Within-condition refitting restored final-layer probe accuracy under C3 from 42.19% to 86.56%.

## Repository Contents

- `Internal_Behavioral_Evaluation_01.ipynb` — Experimental implementation and visualization code.
- `dataset_manifest.json` — Dataset configuration and selected intent classes.
- `final_condition_summary.csv` — Primary evaluation results.
- Additional CSV files — Layer-wise probing, diagnostic controls, lexical baselines, and statistical analyses.

## Reproducibility

The experimental notebook documents dataset preparation, prompt construction, hidden-state extraction, classifier fitting, evaluation, diagnostic recovery, and statistical analysis.

The original experiments were conducted in Google Colab using an NVIDIA Tesla T4 GPU and FP16 model inference.

## Limitations

The study is restricted to a single model, a selected 16-class intent classification task, and four fixed prompt conditions. Probe accuracy does not establish causal utilization of information during generation.

## Article

*Same Model, Different Verdicts: Representation Geometry and Measurement Reliability under Prompt-Induced Distribution Shift.*

## Data Attribution

BANKING77 is available from [PolyAI/banking77](https://huggingface.co/datasets/PolyAI/banking77) under the CC BY 4.0 license.

## Author

Lian Kim
