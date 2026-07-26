# The Applied AI Universe: Adversarial Defenses Coding Guide
### *Hardening Every Model in the AI Universe*

[![Open Classical Notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Adversarial_Defenses_Classical.ipynb)
[![Open Hybrid & Quantum Notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Adversarial_Defenses_Hybrid_Quantum.ipynb)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://tensorflow.org/)
[![PennyLane](https://img.shields.io/badge/PennyLane-quantum-blueviolet.svg)](https://pennylane.ai/)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-models-yellow.svg)](https://huggingface.co/)

---

<p align="center">
  <em>Book 1 builds the models. Book 2 breaks them. Book 3 hardens them — all within one shared model universe.</em>
</p>

---

## Overview

This repository is **Book 3** of *The Applied AI Universe* series. Book 2 attacks the models created in Book 1; Book 3 reconstructs those attacks and applies a corresponding defense to each victim.

The notebooks do not treat success against a static, original attack as sufficient evidence of robustness. Each experiment follows the same evaluation loop:

1. reconstruct the Book 2 victim and attack;
2. measure the undefended result;
3. apply the defense;
4. measure clean and post-defense performance;
5. re-attack the defended system with an adaptive adversary that knows the defense is present; and
6. save figures, metrics, and leaderboards to Google Drive.

The notebooks intentionally retain weak, partial, and failed defenses. Negative results are part of the defensive evaluation rather than being removed from the record.

## Repository Notebooks

| Notebook | Coverage |
|---|---|
| **`Adversarial_Defenses_Classical.ipynb`** | 29 defenses spanning symbolic AI, classical machine learning, neural networks, deep learning, reinforcement learning, generative AI, NLP, diffusion, PEFT/LoRA, and state-space models |
| **`Adversarial_Defenses_Hybrid_Quantum.ipynb`** | 6 hybrid and quantum defenses covering QAOA, VQC, Hybrid QNN, VQE, Quantum-Kernel SVM, and QGAN on PennyLane simulators |

> The uploaded quantum notebook may appear locally with a duplicate-download suffix such as `(1)`. The canonical repository filename used by the badges is `Adversarial_Defenses_Hybrid_Quantum.ipynb`.

---

## Disclaimer

This repository is intended solely for **education, reproducible defensive research, and authorized security evaluation**. The attacks and defenses are applied only to the author's own models and publicly available benchmark datasets.

Reported performance depends on random seeds, runtime environment, package versions, compute resources, training budget, and cached model state. The included quantum experiments run on classical simulators through PennyLane's `default.qubit` or `lightning.qubit`; no physical quantum computer is required.

A defense that improves performance against the original attack may still fail against an adaptive or stronger attack. The notebooks report those failures explicitly.

---

## Interactive Notebooks

GitHub may time out while rendering large notebooks. Open them directly in Google Colab or use nbviewer.

### Classical Adversarial Defenses

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Adversarial_Defenses_Classical.ipynb)
[![View with nbviewer](https://img.shields.io/badge/render-nbviewer-orange.svg)](https://nbviewer.org/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Adversarial_Defenses_Classical.ipynb)

### Hybrid and Quantum Adversarial Defenses

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Adversarial_Defenses_Hybrid_Quantum.ipynb)
[![View with nbviewer](https://img.shields.io/badge/render-nbviewer-orange.svg)](https://nbviewer.org/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Adversarial_Defenses_Hybrid_Quantum.ipynb)

---

# Defense Catalog — Classical Notebook

## Module 1 — Symbolic AI

| Victim | Attack Defended | Defense |
|---|---|---|
| Planning | Obstacle injection | Signed, integrity-checked occupancy-map validation |
| Expert System | Knowledge-base poisoning through rule injection | Provenance-verified rule registry |
| Fuzzy Logic | Membership-function shift | Input clamping and calibration-bound enforcement |

## Module 2 — Classical Machine Learning

| Victim | Attack Defended | Defense |
|---|---|---|
| Supervised classifier (Iris) | Adversarial evasion | Adversarial training |
| Feature pipeline (Breast Cancer) | Label-flip data poisoning | Training-data sanitization |
| Semi-supervised classifier | Pseudo-label poisoning | Confidence-threshold filtering |
| Unsupervised K-Means | Centroid poisoning | Outlier-resistant clustering |
| Ensemble classifier | Black-box evasion and transfer | Disagreement-based rejection |
| Regression | Adversarial input perturbation | Huber robust regression |

## Module 3 — Neural Networks

| Victim | Attack Defended | Defense |
|---|---|---|
| MLP (MNIST) | FGSM/PGD-style evasion | Adversarial training |
| CNN (MNIST) | FGSM/PGD-style evasion | Adversarial training |
| Perceptron | Boundary perturbation | Maximum-margin retraining |
| LSTM/RNN sine forecaster | Temporal input perturbation | Adversarial training |
| Self-Organizing Map | Input perturbation and BMU drift | Five-SOM ensemble consensus with Gaussian augmentation |

## Module 4 — Deep Learning and Reinforcement Learning

| Victim | Attack Defended | Defense |
|---|---|---|
| DNN (CIFAR-10) | FGSM/PGD-style evasion | Adversarial training |
| MobileNetV2 transfer model | FGSM/PGD | Adversarial training on the frozen-base classification head |
| GAN discriminator | Membership inference | Differentially private training / DP-SGD |
| Attention mechanism | Key perturbation | Key normalization and randomized smoothing |
| Dropout network | FGSM | Randomized smoothing |
| Deep RL / Q-Learning | Reward poisoning | Reward clipping and median aggregation |
| Capsule Network | FGSM | Batched adversarial training |
| Deep Belief Network | Black-box evasion | Reconstruction-error anomaly detection |

## Modules 5–6 — Generative AI and Modern Architectures

| Victim | Attack Defended | Defense |
|---|---|---|
| N-Gram language model | Token injection | Out-of-vocabulary filtering |
| Pretrained NLU | Homoglyph substitution | Unicode canonicalization and input normalization |
| Retrieval chatbot | Query perturbation | Query normalization |
| RLHF reward model | Reward hacking through response length | Reward clipping with a length penalty |
| Diffusion model (DDPM) | Membership inference | Differentially private training / DP-SGD |
| LoRA / PEFT adapter | Rare-token backdoor | Trigger scanning plus Fine-Pruning |
| Mamba / state-space model | Token perturbation | Curriculum-based adversarial training |

---

# Defense Catalog — Hybrid and Quantum Notebook

| Victim | Attack Defended | Defense | Executed Result |
|---|---|---|---|
| QAOA | Parameter poisoning | SHA-256 parameter-integrity verification and checkpoint recovery | MaxCut value held at **2.77/4.0**, compared with **2.00** when undefended |
| VQC | Quantum input-gradient attack | PGD adversarial training | Robust accuracy increased from **0.833 to 0.861** |
| Hybrid Quantum-Classical NN | FGSM | Adversarial training | Robust accuracy increased from **0.380 to 0.460** |
| VQE | Parameter-noise injection | SHA-256 parameter-integrity verification and checkpoint recovery | Energy held at approximately **−1.414**, compared with **−0.985** when undefended |
| Quantum-Kernel SVM | Kernel-boundary evasion | Distance-based anomaly rejection | Robust accuracy increased from **0.050 to 0.350**, then fell to **0.250** under a threshold-aware adaptive attack |
| QGAN | Generator-weight poisoning | SHA-256 parameter-integrity verification and checkpoint recovery | Generator mean remained near the **0.5** target under adaptive weight tampering |

---

## Executed Classical Results

The classical notebook's saved leaderboard contains **29 defended victims**. Representative executed results include:

| Victim | Undefended Robust | Defended Robust | Adaptive Finding |
|---|---:|---:|---|
| Planning | 0.000 | 1.000 | Integrity restoration recovered the valid plan |
| Semi-supervised classifier | 0.638 | 0.983 | Confidence filtering substantially reduced pseudo-label poisoning |
| K-Means | 0.106 | 0.792 | Centroid shift fell from 8.46 to 0.26 |
| CNN on MNIST | 0.035 | 0.659 | Large gain against the evaluated attack |
| MobileNetV2 transfer model | 0.133 | 0.492 | Multi-step adaptive PGD reduced robustness to 0.002 |
| Deep RL / Q-Learning | 0.140 | 0.820 | Defense failed when poisoned readings exceeded the median's 50% breakdown point |
| Self-Organizing Map | 0.329 | 0.315 | Defense did not improve the original result and weakened under a larger perturbation |
| Diffusion model | 0.511 | 0.491 | Membership-inference accuracy remained near chance; the notebook retains the negative nominal gain |
| LoRA / PEFT | — | 0.000 | The evaluated Fine-Pruning defense did not recover robust performance |
| Mamba / SSM | — | 0.731 | Adversarial training produced graceful degradation under the evaluated perturbation |

These values are run outputs, not guarantees. Re-running training can produce different numerical results.

---

## Adaptive-Attack Evaluation

Every defense cell contains an adaptive check appropriate to the defended system. Examples include:

- crafting PGD directly against an adversarially trained classifier;
- recomputing a perturbation against the defended decision boundary;
- increasing perturbation magnitude beyond the training or smoothing range;
- fitting a new membership-inference threshold to the defended generative model;
- constructing a threshold-aware evasion attack against anomaly rejection;
- increasing the fraction of poisoned reward observations;
- applying subtle parameter changes that preserve shape while violating stored checksums; and
- replacing an out-of-vocabulary token attack with an in-vocabulary contextual attack.

This distinction is essential: improvement against an attack generated for the undefended model does not by itself establish robustness.

---

## Metrics and Visualizations

Each experiment writes a standardized scorecard containing the applicable fields:

| Metric | Meaning |
|---|---|
| `clean` | Performance on unmodified inputs or parameters |
| `robust` | Performance after the evaluated defense and attack |
| `ASR` | Attack-success rate, where applicable |
| `Linf` | Maximum absolute perturbation |
| `L2` | Euclidean perturbation norm |
| `extra` | Defense-specific measurements and explanatory notes |

For integrity defenses, the primary result is whether corrupted parameters or weights were detected, rejected, and replaced with a trusted checkpoint. Input-space perturbation norms do not apply to those experiments.

Figures and CSV leaderboards are saved throughout execution.

---

## Google Drive Outputs

```text
MyDrive/
├── AI_Universe_Adversarial_Defenses/
│   ├── datasets/
│   ├── models/
│   ├── def_*.png
│   └── leaderboard_classical.csv
└── AI_Universe_Adversarial_Defenses_Quantum/
    ├── def_*.png
    └── quantum_defense_leaderboard.csv
```

The notebooks cache downloaded datasets and trained model weights in Google Drive so later sessions can reuse them.

Run the setup/engine cell near the top of each notebook once per Colab session. It mounts Drive, creates output directories, installs required packages, and defines shared utilities such as `Scorecard`, `log`, `savefig`, `acc`, and perturbation-statistics helpers.

---

## Technologies Used

| Area | Stack |
|---|---|
| Classical machine learning | scikit-learn |
| Deep learning | TensorFlow / Keras |
| Generative AI and NLP | Hugging Face Transformers, PEFT, and PyTorch |
| Adversarial evaluation | Gradient-based, query-based, poisoning, integrity, anomaly-detection, and membership-inference experiments |
| Hybrid and quantum ML | PennyLane with `default.qubit` and `lightning.qubit` |
| Integrity verification | Python `hashlib` with SHA-256 |
| Reproducible storage | Google Colab and Google Drive |

---

## Suggested Execution Order

1. Open a notebook in Google Colab.
2. Run the setup/engine cell.
3. Allow Google Drive access.
4. Run cells from top to bottom because later modules use shared utilities and cached assets.
5. Review each original-attack scorecard and its adaptive check together.
6. Inspect the generated figures and CSV leaderboard in Google Drive.
7. Treat weak and failed defenses as findings, not as cells to omit.

---

## Further Reading

| Topic | Reference |
|---|---|
| Adversarial training | Madry et al., *Towards Deep Learning Models Resistant to Adversarial Attacks* |
| Randomized smoothing | Cohen et al., *Certified Adversarial Robustness via Randomized Smoothing* |
| Data poisoning and adversarial ML | Biggio and Roli, *Wild Patterns: Ten Years After the Rise of Adversarial Machine Learning* |
| Adaptive evaluation | Carlini et al., *On Evaluating Adversarial Robustness* |
| Differential privacy | Abadi et al., *Deep Learning with Differential Privacy* |
| Fine-Pruning | Liu et al., *Fine-Pruning: Defending Against Backdooring Attacks on Deep Neural Networks* |
| Quantum adversarial ML | Lu et al., *Quantum Adversarial Machine Learning* |

---

**Topics:** `adversarial-defenses` `adversarial-training` `machine-learning-security` `adaptive-attacks` `randomized-smoothing` `differential-privacy` `data-sanitization` `model-integrity` `model-hardening` `tensorflow` `pytorch` `pennylane` `quantum-machine-learning` `huggingface` `peft` `lora` `mamba` `ai-security` `red-team` `blue-team` `mlsecops` `cybersecurity` `educational`
