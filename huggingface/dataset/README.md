---
license: cc-by-4.0
task_categories:
- image-classification
language:
- en
tags:
- flood
- data-leakage
size_categories:
- n<1K
configs:
- config_name: hanoi_annotations
  data_files: hanoi_annotations.csv
---

# STURM-FloodDepth grouped splits and Hanoi pilot annotations

## Files

- `splits_E0prime_E1.json`: 20 random splits (`E0'`) and 20 splits grouped by source image (`E1`) of the 3,367 crops of STURM-FloodDepth Flooded Cars.
- `audit_leakage.csv`: share of validation and test crops that have a crop from the same source image in training (official split).
- `hanoi_annotations.csv`: 114 car crops from 69 news photos of floods in Hanoi. Columns: crop id, photo id, article link, event, scene, box in pixels of the photo as collected (after the 20% expansion used for cropping), level given by each annotator, final level.

## Annotation

Two annotators labelled all crops independently on the five-level scale of the original study. Weighted Cohen's kappa was 0.683 and exact agreement 50%. For the 57 crops that differed, both annotators then agreed to use the level of annotator B. One crop marked uncertain by both has no final level.

## Limitations

The pilot is small, contains no Level 4 crop, and is not a representative sample of Hanoi streets. **The photos are not included**; they belong to the news outlets.

## Source

The split files refer to [STURM-FloodDepth Flooded Cars](https://doi.org/10.5281/zenodo.14833532) (Notarangelo, 2025, CC BY 4.0). Source images are inferred from file names and are not confirmed by the authors.

- Project website and paper: https://yancytran.github.io/flood-level-replication/
- Code: https://github.com/yancytran/flood-level-replication
