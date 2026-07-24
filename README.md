# The Applied AI Universe: Adversarial Defenses Coding Guide
### *Hardening Every Model in the AI Universe*

[![Open Classical Notebook In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Book3_Adversarial_Defenses_Classical.ipynb)
[![Open Quantum Notebook In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Book3_Adversarial_Defenses_Hybrid_Quantum.ipynb)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://tensorflow.org/)
[![PennyLane](https://img.shields.io/badge/PennyLane-quantum-blueviolet.svg)](https://pennylane.ai/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-models-yellow.svg)](https://huggingface.co/)

---

<p align="center">
  <em>Book 1 builds the models. Book 2 breaks them. Book 3 hardens them — sharing one model zoo.</em>
</p>

---

## Overview

This repository is **Book 3** of *The Applied AI Universe* series. Where Book 2 attacked every victim Book 1 built, Book 3 **defends** each one against the exact attack that broke it. Every defense targets the specific vulnerability Book 2 demonstrated — no generic hardening, no defense without a matching real attack behind it.

Each cell follows a consistent loop: **reconstruct the Book 2 attack → apply the defense → measure clean vs. robust performance → score it → re-attack with an adaptive adversary who already knows the defense is in place**. A gain against the original attack alone is not reported as success; the adaptive check is the real result. Results and a master leaderboard are written to Google Drive.

| Notebook | Coverage |
|---|---|
| **`Book3_Adversarial_Defenses_Classical.ipynb`** | Defenses for symbolic AI, classical ML, neural networks, deep learning, and generative-model victims from Book 2 |
| **`Book3_Adversarial_Defenses_Hybrid_Quantum.ipynb`** | 6 hybrid/quantum defenses on the `default.qubit` / `lightning.qubit` simulators: QAOA, VQC, Hybrid QNN, VQE, Quantum-Kernel SVM, QGAN |

---

## Disclaimer

This repository is intended for **educational and defensive-research purposes only**. It demonstrates real, executed defenses against the adversarial attacks documented in Book 2, including cases where a defense only partially worked or weakened under an adaptive attacker — that result is reported honestly rather than omitted. The techniques here are applied **only** to the author's own models on publicly available benchmark datasets. Results, accuracy metrics, and defense effectiveness vary with runtime environment, library versions, hardware, and training budget. Quantum circuit simulations run entirely on classical hardware using software simulators (PennyLane `default.qubit` / `lightning.qubit`) — no physical quantum hardware is used. This work reflects the views of the author and not those of California Polytechnic State University, San Luis Obispo, or any affiliated institution.

---

## Interactive Notebooks

> GitHub may time out rendering large notebooks. Use the Colab badges to open and run them directly, or view them via nbviewer below.

### Classical Adversarial Defenses

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Book3_Adversarial_Defenses_Classical.ipynb)
[![nbviewer](https://img.shields.io/badge/render-nbviewer-orange.svg)](https://nbviewer.org/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Book3_Adversarial_Defenses_Classical.ipynb)

### Hybrid & Quantum Adversarial Defenses

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Book3_Adversarial_Defenses_Hybrid_Quantum.ipynb)
[![nbviewer](https://img.shields.io/badge/render-nbviewer-orange.svg)](https://nbviewer.org/github/ericyoc/the_applied_ai_universe_adversarial_defenses/blob/main/Book3_Adversarial_Defenses_Hybrid_Quantum.ipynb)

---

## Defense Catalog — Classical Notebook

Every defense targets the exact Book 2 attack on the same victim.

### Module 1 — Symbolic AI

| Victim | Book 2 Attack Defended | Defense |
|---|---|---|
| Planning | Obstacle injection | Signed, integrity-checked occupancy-map validation |
| Expert System | Knowledge-base poisoning (rule injection) | Provenance-verified rule registry |
| Fuzzy Logic | Membership-function shift | Calibration clamping against out-of-range shifts |

### Module 2 — Machine Learning

| Victim | Book 2 Attack Defended | Defense |
|---|---|---|
| Supervised (Iris) | FGSM / HopSkipJump evasion | Adversarial training |
| Feature Pipeline (Breast Cancer) | Label-flip data poisoning | Data sanitization before training |
| Regression | Adversarial input perturbation | Robust (Huber) regression |
| Semi-Supervised | Pseudo-label poisoning | Confidence-threshold filtering |
| Unsupervised (K-Means) | Centroid poisoning | Outlier-resistant estimator |
| Ensemble | Black-box evasion + transfer | Query rate-limiting and disagreement checks |

### Module 3 — Neural Networks

| Victim | Book 2 Attack Defended | Defense |
|---|---|---|
| MLP (MNIST) | FGSM / PGD | Adversarial training |
| CNN (MNIST) | FGSM / PGD | Adversarial training |
| Dropout Net | FGSM | Randomized smoothing (certified-style defense) |

### Module 4 — Deep Learning

| Victim | Book 2 Attack Defended | Defense |
|---|---|---|
| DNN (CIFAR-10) | FGSM / PGD | Adversarial training |
| Reinforcement Learning | Reward poisoning | Reward sanitization |

### Module 5 — Generative AI

| Victim | Book 2 Attack Defended | Defense |
|---|---|---|
| Pretrained NLU | Homoglyph substitution | Input canonicalization / normalization |
| Retrieval Chatbot | Query perturbation | Query normalization |
| RLHF | Reward hacking (length exploit) | Reward clipping with length penalty |

---

## Defense Catalog — Quantum Notebook

Every result below is real, executed output, verified against an adaptive attacker who already knows the defense is in place.

| Victim | Book 2 Attack Defended | Defense | Result |
|---|---|---|---|
| QAOA | Parameter poisoning | Checksum-verified parameter integrity | cut held at 2.77 / 4.0 (was 2.00 undefended) |
| VQC | Quantum FGSM (input gradient) | PGD-based adversarial training | robust acc 0.83 → 0.86 (undefended baseline in this notebook; Book 2's original run reported 0.78) |
| Hybrid QNN | FGSM | Adversarial training | robust acc 0.38 → 0.46 |
| VQE | Parameter-noise injection | Checksum-verified parameter integrity | E held at −1.414 (was −0.985 undefended) |
| Quantum-Kernel SVM | Kernel-boundary evasion | Distance-based anomaly rejection | robust acc 0.05 → 0.35 (falls to 0.25 under an adaptive, threshold-aware attacker) |
| QGAN | Generator weight poisoning | Checksum-verified parameter integrity | gen μ held at 0.51 (target 0.5, was 0.51 undefended) |

---

## Metrics & Visualization

Every defense reports a standard **Scorecard**: clean accuracy, robust (post-defense) accuracy, attack-success rate (ASR) against the original attack, and L∞/L₂ perturbation norms where applicable. Every defense cell also runs an **adaptive check**: the same attack family re-run against a model or system that already has the defense in place, so a gain that only beats the original, undefended attack is never reported as the final result. Parameter/weight-integrity defenses (QAOA, VQE, QGAN) report whether the corrupted parameters were detected and rejected, since there is no input-space perturbation to measure in those cases.

## Drive Outputs

```
AI_Universe_Adversarial_Defenses/            # classical figures + leaderboard_classical.csv
AI_Universe_Adversarial_Defenses_Quantum/    # quantum figures + quantum_defense_leaderboard.csv
```

Victim weights and Book 2 attack configurations are reconstructed from Book 2 code and cached to Drive on first run. Run the **engine/setup cell at the top of each notebook once per session** — it defines `Scorecard`, `log`, `savefig`, `acc`, `pstats`, and the Drive paths that every defense cell uses.

## Technologies Used

| Area | Stack |
|---|---|
| Classical ML | scikit-learn |
| Deep learning | TensorFlow / Keras (adversarial training via GradientTape) |
| Generative / NLP | HuggingFace Transformers, PEFT, PyTorch |
| Quantum / hybrid | PennyLane (`default.qubit`, `lightning.qubit`) |
| Integrity verification | Python `hashlib` (SHA-256 parameter checksums) |

## Further Reading

| Topic | Reference |
|---|---|
| Adversarial training | Madry et al., *Towards Deep Learning Models Resistant to Adversarial Attacks* |
| Certified robustness | Cohen et al., *Certified Adversarial Robustness via Randomized Smoothing* |
| Data poisoning defenses | Biggio & Roli, *Wild Patterns* |
| Adaptive-attack evaluation | Carlini & Wagner, *Towards Evaluating the Robustness of Neural Networks* |
| Quantum adversarial ML | Lu et al., *Quantum Adversarial Machine Learning* |

---

**Topics:** `adversarial-defenses` `adversarial-training` `machine-learning-security` `randomized-smoothing` `certified-robustness` `data-sanitization` `model-hardening` `tensorflow` `pennylane` `quantum-machine-learning` `ai-security` `huggingface` `red-team` `blue-team` `mlsecops` `cybersecurity` `educational`

---
