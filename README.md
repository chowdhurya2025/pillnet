# PillNet: Recognizing Pharmaceutical Drugs from Images with AlexNet

**Live website:** https://chowdhurya2025.github.io/pillnet/
**Author:** Anifa Chowdhury · Mathematics for Data Science · Fall 2026

An image classifier that identifies 10 common drugs from photos, as a second check against medication errors.

## Results (test accuracy)
| Experiment | Test acc. |
|---|---|
| A: AlexNet from scratch (baseline) | 65.9% |
| B: No augmentation | 58.0% |
| C: Learning rate 1e-3 | 56.7% |
| E: Batch size 16 | 79.4% |
| F: ResNet18 from scratch | 85.1% |
| D: AlexNet pretrained | 96.6% |
| G: ResNet18 pretrained | **99.2%** |

## Files
- `PillNet_FINAL.ipynb`: Colab notebook (AlexNet in PyTorch, 7 experiments, Weights & Biases logging)
- `index.html`, `approach.html`, `results.html`: project website
- `figures/`: plots from the notebook and `results.json`

Dataset: Kaggle `vencerlanz09/pharmaceutical-drugs-and-vitamins-synthetic-images` (CC BY-SA 3.0).
