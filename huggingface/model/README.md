---
license: apache-2.0
pipeline_tag: image-classification
library_name: tf-keras
tags:
- flood
- resnet
---

# Flood-level classifier, ResNet-v2-50 fine-tuned on STURM-FloodDepth

Predicts one of five flood levels (0: not flooded, 4: deepest) from a crop of one car.

- **Input:** RGB crop, 224 x 224, values 0 to 255 (scaling is inside the model).
- **Output:** five probabilities, Level 0 to Level 4.
- **Backbone:** TF Hub ResNet-v2-50, ImageNet, version 4, all layers fine-tuned.
- **Training data:** official training split of [STURM-FloodDepth Flooded Cars](https://doi.org/10.5281/zenodo.14833532), 2,692 crops.
- **Hyperparameters:** Adam, learning rate 0.000184, dropout 0.327896, batch size 8, 76 epochs, label smoothing 0.1, L2 0.0001.

## Results

| Test data | Macro-F1 | Accuracy |
|---|---|---|
| Official test split (340 crops) | 0.642 (95% CI 0.589–0.693) | 0.644 |
| Hanoi pilot (113 crops, Levels 0–3) | 0.572 (95% CI 0.404–0.684) | 0.655 |

The original study reports macro-F1 0.73 for its fine-tuned model; this reproduction does not reach that value. In the official split, 65.0% of test crops share a source image with a training crop, so the first row may be optimistic.

## Loading

```python
import tf_keras, tensorflow_hub as hub
model = tf_keras.models.load_model("model_E0_finetune", custom_objects={"KerasLayer": hub.KerasLayer})
```

## Limitations

A research model for cars only. Do not use it alone to decide whether a road is safe: on the Hanoi pilot, 10 of 16 Level 3 crops were predicted as Level 2, which is shallower than labelled.

- Project website and paper: https://yancytran.github.io/flood-level-replication/
- Code: https://github.com/yancytran/flood-level-replication
