# Attack Detection and Defense in Machine Learning 🛡️🚦

A machine learning security project that attacks a traffic-sign recognition CNN in two ways (**poisoning its training data** and **fooling it with adversarial images**) and then builds and evaluates defenses to make it more robust.

Team project for **INFO-6149 Machine Learning Security** at Fanshawe College, by Daniel Cardoso Pina Costa Magalhaes, Nisarg Thanki and Rodrigo Vicentini Dos Santos.

## Key results

| Experiment | Result |
|---|---|
| Clean CNN baseline (43 traffic-sign classes) | **99.11%** accuracy |
| Label-flipping poisoning, 14% of training labels | Clean test accuracy dropped only to 97.94% |
| White-box PGD attack, ε = 0.03 | Accuracy fell to **25.7%** |
| Black-box transfer attack, ε = 0.03 | 26.0% attack success rate |
| **PGD adversarial training (AT-8)** | Robust accuracy at ε = 0.03 rose from 25.9% to **68.1%**, keeping 92.0% clean accuracy |

The results show the classic trade-off: defenses that make the model much harder to fool cost a few points of clean accuracy.

## What the project covers

**Attacks**
- **Training-time data poisoning:** label flipping at 2%, 5%, 10% and 14% contamination
- **White-box attacks:** FGSM and PGD (ε up to 0.1)
- **Black-box attacks:** adversarial examples made on a surrogate CNN and transferred to the target model
- **Cross-attack evaluation** of poisoned models

**Defenses**
- **Isolation Forest** sanitization to detect and remove suspicious training samples
- **Weight clipping**
- **Randomized smoothing** (σ = 0.12 and 0.25)
- **PGD adversarial training** (ε = 0.08 and 0.16)

**Evaluation**
- Clean accuracy vs robust accuracy, attack success rate, training and inference cost
- McNemar statistical tests against the baseline
- Gradient-masking checks, decision-boundary visualizations and gradient-sensitivity analysis

## Dataset

[German Traffic Sign Recognition Benchmark (GTSRB)](https://benchmark.ini.rub.de/gtsrb_dataset.html): 43 classes, images resized to 32×32 RGB and normalized to [0, 1]. The dataset is not included in this repository because of its size.

## Tech stack

Python · TensorFlow · PyTorch · scikit-learn · OpenCV · NumPy · pandas · Matplotlib · seaborn

## Files

- `INFO_6149_Machine_Learning_Security.ipynb` – full notebook: baseline, attacks, defenses and evaluation
- `Project report.pdf` – technical report with all result tables
