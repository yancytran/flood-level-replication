# How far can flood-level predictions from car images be trusted?

Reproduction of the STURM-FloodDepth flood-level classifier, a data-leakage audit, and a pilot test on flood photos from Hanoi.

[Paper](docs/paper.pdf) | [Website](https://yancytran.github.io/flood-level-replication/) | [Dataset](https://huggingface.co/datasets/anhs2608/flood-level-replication) | [Model](https://huggingface.co/anhs2608/flooddepth-resnetv2-50-sturm)

## Overview

This project asks three questions about the published STURM-FloodDepth classifier, which assigns one of five flood levels to a car image.

1. **Can the published scores be reproduced?** On the official split, the frozen model reaches a macro-F1 of 0.630 against the published 0.64, which lies inside our 95% confidence interval. The fine-tuned model reaches 0.642 against 0.73, which lies outside it.
2. **Does the way the data is split raise the score?** With the frozen model, random splits score 3.2 percentage points higher than splits grouped by source image (95% CI 1.1–5.3). With the fine-tuned model, five runs per rule leave the comparison inconclusive.
3. **How does the model perform in Hanoi, and when should a prediction be trusted?** On 113 crops from Hanoi, the fine-tuned model reaches a macro-F1 of 0.572, and more confident predictions are more often correct (AUROC 0.640). Both values change with the annotator.

## Results

| Model | Test data | Runs | Macro-F1 | Accuracy |
|---|---|---|---|---|
| Frozen | Official split, reported by the original study | – | 0.64 | 0.63 |
| Frozen | Official split, ours | 1 | 0.630 (95% CI 0.573–0.681) | 0.635 |
| Frozen | Random split | 20 | 0.633 ± 0.032 | 0.639 |
| Frozen | Grouped split | 20 | 0.601 ± 0.038 | 0.612 |
| Fine-tuned | Official split, reported by the original study | – | 0.73 | 0.74 |
| Fine-tuned | Official split, ours | 1 | 0.642 (95% CI 0.589–0.693) | 0.644 |
| Fine-tuned | Random split | 5 | 0.676 ± 0.029 | 0.675 |
| Fine-tuned | Grouped split | 5 | 0.642 ± 0.041 | 0.659 |
| Fine-tuned | Hanoi pilot (113 crops, Levels 0–3) | 1 | 0.572 (95% CI 0.404–0.684) | 0.655 |

On the Hanoi pilot, the AUROC of the model's confidence for separating correct from wrong predictions is 0.640 (95% CI 0.524–0.752). This result depends on the labels: see `results/hanoi/label_sensitivity_hanoi.csv`.

## Repository structure

```
notebooks/   01 leakage audit and frozen model | 02 fine-tuning | 03 Hanoi pilot
results/     frozen, finetuned, finetuned_augmentation, hanoi: csv and json files with the scores
splits/      official train, val and test lists; the 20 random and 20 grouped splits
docs/        project website (GitHub Pages) and paper
huggingface/ dataset card, Hanoi annotations and model card published on Hugging Face
```

## Data

- **STURM-FloodDepth Flooded Cars**: 3,367 car crops, five levels, CC BY 4.0, [10.5281/zenodo.14833532](https://doi.org/10.5281/zenodo.14833532). The notebooks download it automatically.
- **Hanoi pilot**: links, boxes and labels are in the dataset repository. The photos belong to the news outlets and are not redistributed.

## How to reproduce

Install the versions in `requirements.txt`, or open the notebooks in Colab or Kaggle, where the first cell installs them.

| Step | Notebook | Hardware | Time |
|---|---|---|---|
| 1. Leakage audit, frozen model, random and grouped splits | `01_leakage_audit_and_baseline.ipynb` | GPU T4 | about 30 min of training |
| 2. Fine-tuning on the official, random and grouped splits | `02_finetune_E0_E0prime_E1.ipynb` | GPU T4 | about 45 min per run, 11 runs |
| 3. Hanoi pilot | `03_hanoi_pilot.ipynb` | CPU | a few minutes |

In the notebooks, `E0` is the official split, `E0'` the random split and `E1` the grouped split. All runs use fixed seeds. Notebook comments are in Vietnamese. The runs in `results/finetuned_augmentation` use notebook 02 with `AUGMENT = True`.

## Hyperparameters

| | Frozen | Fine-tuned |
|---|---|---|
| Learning rate | 0.000282 | 0.000184 |
| Dropout | 0.149755 | 0.327896 |
| Batch size | 32 | 8 |
| Epochs | 82 | 76 |

Both use Adam, label smoothing 0.1 and L2 0.0001. The original study does not state these three for fine-tuning.

## Citation

See `CITATION.cff`. Please also cite the original study:

```bibtex
@article{notarangelo2025,
  author  = {Notarangelo, Nicla M. and Wirion, Charlotte and van Winsen, Frankwin},
  title   = {STURM-FloodDepth: A deep learning pipeline for mapping urban flood depth using street-level and oblique aerial imagery},
  journal = {Geomatica}, volume = {77}, number = {2}, pages = {100061}, year = {2025},
  doi     = {10.1016/j.geomat.2025.100061}
}
```

## References

- N. M. Notarangelo, C. Wirion, F. van Winsen. STURM-FloodDepth: A deep learning pipeline for mapping urban flood depth using street-level and oblique aerial imagery. *Geomatica*, 2025. [doi](https://doi.org/10.1016/j.geomat.2025.100061)
- N. Notarangelo. STURM-FloodDepth flooded cars [data set]. Zenodo, 2025. [doi](https://doi.org/10.5281/zenodo.14833532)
- S. Kapoor, A. Narayanan. Leakage and the reproducibility crisis in machine-learning-based science. *Patterns*, 2023. [doi](https://doi.org/10.1016/j.patter.2023.100804)
- D. R. Roberts et al. Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. *Ecography*, 2017. [doi](https://doi.org/10.1111/ecog.02881)
- K. He, X. Zhang, S. Ren, J. Sun. Deep residual learning for image recognition. *CVPR*, 2016. [doi](https://doi.org/10.1109/CVPR.2016.90)

## License

Code: MIT. Split files and Hanoi annotations: CC BY 4.0.
