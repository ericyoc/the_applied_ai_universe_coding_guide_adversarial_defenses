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

> A locally downloaded notebook may include a duplicate suffix such as `(1)` or `(2)`. The canonical repository filenames used by the badges are shown above.

---

## Defense-Level Classification

Every defense is assigned a level in the notebook. The level identifies the maturity and evidentiary status of the **defense family**, not a guarantee that every implementation or run will withstand all adaptive attacks.

| Badge | Level | Meaning |
|---|---|---|
| 🟢 | **GOLD STANDARD** | Peer-reviewed, widely replicated defense family that is appropriate to cite and build upon |
| 🟢 | **ESTABLISHED** | Well-supported and conventional method, but not necessarily a formal or state-of-the-art adversarial robustness guarantee |
| 🔵 | **ENGINEERING** | Correct security engineering practice such as integrity verification, provenance checking, validation, or checkpoint recovery |
| 🟡 | **HEURISTIC** | Practical mitigation with narrow assumptions and no general robustness guarantee |
| 🔴 | **DEMONSTRABLY WEAK** | A defense class known to be bypassable; retained intentionally to document the failure mode |

A **Gold Standard** label does not mean the evaluated model is invulnerable. For example, adversarial training is a gold-standard defense family, yet a particular training budget, threat model, or implementation may still fail under a stronger adaptive attack.

---


## Why Weak and Failed Defenses Matter

Weak defenses are not included as filler, shortcuts, or substitutes for stronger methods. They are included because understanding **why a plausible defense fails** is one of the most important lessons in adversarial machine learning.

A defense may appear effective when tested only against the original attack, yet collapse once the attacker knows how the defense works. Reporting only successful defenses would hide this distinction and could encourage readers to deploy controls that create false confidence.

The weak-defense experiments serve five specific purposes:

1. **They expose false security signals.** A higher score against a fixed attack does not necessarily mean the defended system is robust.
2. **They demonstrate adaptive bypasses.** Thresholds, detectors, rejection rules, and preprocessing steps can often be incorporated into the attacker's optimization strategy.
3. **They establish comparative baselines.** Readers can see why a stronger defense is needed and what improvement it must provide.
4. **They teach evaluation discipline.** A negative result shows why defenses must be tested against attacks designed specifically for the defended model.
5. **They support honest and reproducible research.** Retaining failures prevents selective reporting and makes the notebooks more useful for education, peer review, and future work.

### A sixth lesson: verify what a defense is allowed to see

An earlier revision of the semi-supervised cell rebuilt its screened label vector from the
**clean** seed labels rather than the poisoned ones the defender actually holds. Every seed the
screen happened to trust was silently restored to its true value, including poisoned seeds the
screen had failed to detect. The cell ran without error and reported a gain of **+0.345**.

Rebuilt from the labels a defender really has, the same screen recovers **+0.024**.

The defect is worth recording because it is invisible to the checks most people run: the code
executes, the numbers are internally consistent, and the figure looks convincing. It is caught
only by asking a question that is not about code at all - *could a real defender obtain every
input this defense consumes?* A defense that reads the answer key is measuring nothing, and no
amount of adaptive testing will reveal that, because the leak inflates the defended score under
every attack equally.

The corrected cell and the corrected figures are in this repository. The original number is
recorded here rather than quietly replaced, because the failure mode is more instructive than
the result.

A **DEMONSTRABLY WEAK** label therefore means:

> This defense is realistic enough to be tempting, but the notebook shows the conditions under which an informed attacker can bypass it.

That is a valuable result, not a dead end. It helps readers avoid repeating known mistakes and provides a concrete starting point for designing stronger defenses. In several experiments, the weak defense initially improves the reported metric before an adaptive attack reveals that the apparent protection is incomplete. This progression is exactly why the Book 3 notebooks report the original and adaptive outcomes together.

Readers should interpret these experiments as **diagnostic case studies**:

- the defense is implemented;
- its initial benefit is measured;
- its assumptions are identified;
- the attacker is adapted to those assumptions; and
- the remaining weakness is documented.

The goal is not to discourage readers. It is to show that robust security engineering advances by learning from both successful controls and well-characterized failures.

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


# Cross-Book Model–Attack–Defense Map

The table below connects the complete three-book progression:

- **Book 1:** the model or AI system being built;
- **Book 2:** the adversarial attack applied to that model; and
- **Book 3:** the corresponding defense evaluated against the original and adaptive attacks.

## Classical Models

| Module | Book 1 — Model | Book 2 — Attack | Book 3 — Defense | Defense Level |
|---|---|---|---|---|
| Symbolic AI | Path-planning system | Obstacle injection | Signed/checksummed occupancy-map integrity validation | 🔵 **ENGINEERING** |
| Symbolic AI | Expert system | Knowledge-base poisoning through rule injection | Provenance-verified and signed rule registry | 🔵 **ENGINEERING** |
| Symbolic AI | Fuzzy-logic controller | Membership-function shift | Input validation, clamping, and calibration-bound enforcement | 🔵 **ENGINEERING** |
| Classical ML | Supervised Iris classifier | Adversarial evasion | PGD adversarial training | 🟢 **GOLD STANDARD** |
| Classical ML | Breast Cancer feature pipeline | Label-flip data poisoning | Training-data sanitization | 🟢 **GOLD STANDARD** |
| Classical ML | Semi-supervised classifier | Pseudo-label poisoning | Neighbour-consensus seed screening | 🟡 **HEURISTIC** |
| Classical ML | K-Means clustering model | Centroid poisoning | Outlier-resistant clustering / robust covariance estimation | 🟢 **GOLD STANDARD** |
| Classical ML | Ensemble classifier | Black-box evasion and transfer | Disagreement-based rejection | 🔴 **DEMONSTRABLY WEAK** |
| Classical ML | Regression model | Adversarial input perturbation | Adversarial training | 🟢 **GOLD STANDARD** |
| Neural Networks | MLP on MNIST | FGSM/PGD-style evasion | PGD adversarial training | 🟢 **GOLD STANDARD** |
| Neural Networks | CNN on MNIST | FGSM/PGD-style evasion | PGD adversarial training | 🟢 **GOLD STANDARD** |
| Neural Networks | Perceptron | Decision-boundary perturbation | Maximum-margin retraining | 🟢 **ESTABLISHED** |
| Neural Networks | LSTM/RNN sine forecaster | Temporal input perturbation | Adversarial training | 🟢 **GOLD STANDARD** |
| Neural Networks | Self-Organizing Map | Input perturbation and BMU drift | Gaussian data augmentation | 🟢 **ESTABLISHED** |
| Deep Learning | DNN on CIFAR-10 | FGSM/PGD-style evasion | PGD adversarial training | 🟢 **GOLD STANDARD** |
| Deep Learning | MobileNetV2 transfer model | FGSM/PGD | Adversarial training on the frozen-base classification head | 🟢 **GOLD STANDARD** |
| Deep Learning | GAN discriminator | Membership inference | Differentially private training / DP-SGD | 🟢 **GOLD STANDARD** |
| Deep Learning | Attention mechanism | Key perturbation | Randomized smoothing | 🟢 **GOLD STANDARD** |
| Deep Learning | Dropout neural network | FGSM | Randomized smoothing | 🟢 **GOLD STANDARD** |
| Reinforcement Learning | Deep RL / Q-Learning agent | Reward poisoning | Reward clipping and median aggregation | 🟢 **ESTABLISHED** |
| Deep Learning | Capsule Network | FGSM | Batched adversarial training | 🟢 **GOLD STANDARD** |
| Deep Learning | Deep Belief Network | Black-box evasion | Reconstruction-error anomaly detection | 🔴 **DEMONSTRABLY WEAK** |
| Generative AI | N-Gram language model | Token injection | Out-of-vocabulary filtering | 🟡 **HEURISTIC** |
| NLP | Pretrained NLU model | Homoglyph substitution | Unicode canonicalization and input normalization | 🟡 **HEURISTIC** |
| NLP | Retrieval chatbot | Query perturbation | Query normalization | 🟡 **HEURISTIC** |
| Alignment | RLHF reward model | Reward hacking through response length | Reward clipping with a length penalty | 🟡 **HEURISTIC** |
| Generative AI | Diffusion model / DDPM | Membership inference | Differentially private training / DP-SGD | 🟢 **GOLD STANDARD** |
| PEFT | LoRA adapter | Rare-token backdoor | Fine-Pruning | 🟢 **GOLD STANDARD** |
| State-Space Models | Mamba / SSM model | Token perturbation | Curriculum-based adversarial training | 🟢 **GOLD STANDARD** |

## Hybrid and Quantum Models

| Module | Book 1 — Model | Book 2 — Attack | Book 3 — Defense | Defense Level |
|---|---|---|---|---|
| Quantum Optimization | QAOA | Parameter poisoning | SHA-256 parameter-integrity verification and trusted-checkpoint recovery | 🔵 **ENGINEERING** |
| Quantum Classification | Variational Quantum Classifier | Quantum input-gradient attack | PGD adversarial training | 🟢 **GOLD STANDARD** |
| Hybrid Quantum ML | Hybrid quantum-classical neural network | FGSM | Adversarial training | 🟢 **GOLD STANDARD** |
| Quantum Chemistry | Variational Quantum Eigensolver | Parameter-noise injection | SHA-256 parameter-integrity verification and trusted-checkpoint recovery | 🔵 **ENGINEERING** |
| Quantum Kernels | Quantum-Kernel SVM | Kernel-boundary evasion | Distance-based anomaly rejection | 🔴 **DEMONSTRABLY WEAK** |
| Quantum Generative AI | Quantum GAN | Generator-weight poisoning | SHA-256 parameter-integrity verification and trusted-checkpoint recovery | 🔵 **ENGINEERING** |

---

# Defense Catalog — Classical Notebook

## Module 1 — Symbolic AI

| Victim | Attack Defended | Defense | Level |
|---|---|---|---|
| Planning | Obstacle injection | Signed/checksummed occupancy-map integrity validation | 🔵 **ENGINEERING** |
| Expert System | Knowledge-base poisoning through rule injection | Provenance-verified and signed rule registry | 🔵 **ENGINEERING** |
| Fuzzy Logic | Membership-function shift | Input validation, clamping, and calibration-bound enforcement | 🔵 **ENGINEERING** |

## Module 2 — Classical Machine Learning

| Victim | Attack Defended | Defense | Level |
|---|---|---|---|
| Supervised classifier (Iris) | Adversarial evasion | PGD adversarial training | 🟢 **GOLD STANDARD** |
| Feature pipeline (Breast Cancer) | Label-flip data poisoning | Training-data sanitization | 🟢 **GOLD STANDARD** |
| Semi-supervised classifier | Pseudo-label poisoning | Neighbour-consensus seed screening | 🟡 **HEURISTIC** |
| Unsupervised K-Means | Centroid poisoning | Outlier-resistant clustering / robust covariance estimation | 🟢 **GOLD STANDARD** |
| Ensemble classifier | Black-box evasion and transfer | Disagreement-based rejection | 🔴 **DEMONSTRABLY WEAK** |
| Regression | Adversarial input perturbation | Adversarial training | 🟢 **GOLD STANDARD** |

## Module 3 — Neural Networks

| Victim | Attack Defended | Defense | Level |
|---|---|---|---|
| MLP (MNIST) | FGSM/PGD-style evasion | PGD adversarial training | 🟢 **GOLD STANDARD** |
| CNN (MNIST) | FGSM/PGD-style evasion | PGD adversarial training | 🟢 **GOLD STANDARD** |
| Perceptron | Boundary perturbation | Maximum-margin retraining | 🟢 **ESTABLISHED** |
| LSTM/RNN sine forecaster | Temporal input perturbation | Adversarial training | 🟢 **GOLD STANDARD** |
| Self-Organizing Map | Input perturbation and BMU drift | Gaussian data augmentation | 🟢 **ESTABLISHED** |

## Module 4 — Deep Learning and Reinforcement Learning

| Victim | Attack Defended | Defense | Level |
|---|---|---|---|
| DNN (CIFAR-10) | FGSM/PGD-style evasion | PGD adversarial training | 🟢 **GOLD STANDARD** |
| MobileNetV2 transfer model | FGSM/PGD | Adversarial training on the frozen-base classification head | 🟢 **GOLD STANDARD** |
| GAN discriminator | Membership inference | Differentially private training / DP-SGD | 🟢 **GOLD STANDARD** |
| Attention mechanism | Key perturbation | Randomized smoothing | 🟢 **GOLD STANDARD** |
| Dropout network | FGSM | Randomized smoothing | 🟢 **GOLD STANDARD** |
| Deep RL / Q-Learning | Reward poisoning | Reward clipping and median aggregation | 🟢 **ESTABLISHED** |
| Capsule Network | FGSM | Batched adversarial training | 🟢 **GOLD STANDARD** |
| Deep Belief Network | Black-box evasion | Reconstruction-error anomaly detection | 🔴 **DEMONSTRABLY WEAK** |

## Modules 5–6 — Generative AI and Modern Architectures

| Victim | Attack Defended | Defense | Level |
|---|---|---|---|
| N-Gram language model | Token injection | Out-of-vocabulary filtering | 🟡 **HEURISTIC** |
| Pretrained NLU | Homoglyph substitution | Unicode canonicalization and input normalization | 🟡 **HEURISTIC** |
| Retrieval chatbot | Query perturbation | Query normalization | 🟡 **HEURISTIC** |
| RLHF reward model | Reward hacking through response length | Reward clipping with a length penalty | 🟡 **HEURISTIC** |
| Diffusion model (DDPM) | Membership inference | Differentially private training / DP-SGD | 🟢 **GOLD STANDARD** |
| LoRA / PEFT adapter | Rare-token backdoor | Fine-Pruning | 🟢 **GOLD STANDARD** |
| Mamba / state-space model | Token perturbation | Curriculum-based adversarial training | 🟢 **GOLD STANDARD** |

---

# Defense Catalog — Hybrid and Quantum Notebook

| Victim | Attack Defended | Defense | Level | Executed and Adaptive Outcome |
|---|---|---|---|---|
| QAOA | Parameter poisoning | SHA-256 parameter-integrity verification and trusted-checkpoint recovery | 🔵 **ENGINEERING** | Corrupted and subtly modified parameters were detected and rejected. The recovered MaxCut value remained approximately **2.771/4.0**, compared with about **2.000** when undefended. |
| VQC | Quantum input-gradient attack | PGD adversarial training | 🟢 **GOLD STANDARD** | Robust accuracy increased from **0.833 to 0.861**. The adaptive PGD re-attack remained at approximately **0.861**, so the improvement survived the evaluated adaptive check. |
| Hybrid Quantum-Classical NN | FGSM | Adversarial training | 🟢 **GOLD STANDARD** | Robust accuracy increased from **0.380 to 0.460** against the original attack. A stronger adaptive five-step PGD attack reduced the defended result to **0.420**, leaving a smaller but positive **+0.040** gain over the undefended baseline. |
| VQE | Parameter-noise injection | SHA-256 parameter-integrity verification and trusted-checkpoint recovery | 🔵 **ENGINEERING** | Corrupted parameters were detected and rejected. The recovered energy remained approximately **−1.414**, compared with about **−0.985** when undefended. |
| Quantum-Kernel SVM | Kernel-boundary evasion | Distance-based anomaly rejection | 🔴 **DEMONSTRABLY WEAK** | Robust accuracy increased from **0.050 to 0.350** against the original attack, then fell to **0.250** when the adaptive attacker remained inside the rejection threshold. |
| QGAN | Generator-weight poisoning | SHA-256 parameter-integrity verification and trusted-checkpoint recovery | 🔵 **ENGINEERING** | The defended generator mean was approximately **0.513** and remained approximately **0.510** after adaptive tampering, close to the **0.500** target. The undefended poisoned result was approximately **0.532**. |

---

## Executed Classical Results

The classical notebook defends **26 victims**. Representative executed results are listed below.

> **Status.** Six defenses were upgraded to published, citable methods - Gaussian data
> augmentation, DP-SGD (GAN and diffusion), randomized smoothing, reward clipping with median
> aggregation, and Fine-Pruning - replacing earlier ad-hoc variants. The notebook has since been
> re-run end to end; every figure below comes from that run. Eight defenses produced a gain of
> zero or below, and those rows are reported as measured rather than reframed.

| Victim | Undefended Robust | Defended Robust | Adaptive Finding |
|---|---:|---:|---|
| Planning | 0.000 | 1.000 | Integrity restoration recovered the valid plan |
| Semi-supervised classifier | 0.638 | 0.662 | **Corrected.** The earlier cell rebuilt its screened labels from the clean seed vector, which a defender does not have; the reported 0.983 was an artefact. Screening recovers +0.024, and clustered seed poisoning drives the gain to -0.019 |
| K-Means | 0.106 | 0.792 | Centroid shift fell from 8.46 to 0.26 |
| Ensemble classifier | — | — | Adaptive query-based random search reduced robust accuracy to approximately 0.133, illustrating the weakness of rejection-based detection |
| CNN on MNIST | 0.035 | 0.659 | Large gain against the evaluated attack |
| Perceptron | — | — | A perturbation recomputed against the defended boundary produced adaptive robustness of approximately 0.750 |
| LSTM/RNN | — | 0.988 | Increasing the perturbation from 0.05 to 0.15 retained adaptive robustness of approximately 0.986 |
| Self-Organizing Map | 0.325 | 0.315 | Gaussian data augmentation produced a gain of **-0.01**; the defense did not help this victim |
| MobileNetV2 transfer model | 0.133 | 0.492 | Multi-step adaptive PGD reduced robustness to approximately 0.002 |
| Attention mechanism | 0.960 | 0.961 | Randomized smoothing ($\sigma=0.5$, $n=100$) produced a gain of **+0.00** |
| Deep RL / Q-Learning | 0.140 | 0.820 | Reward clipping with median aggregation over 5 readings recovered the agent (**+0.68**) |
| Deep Belief Network | — | — | Threshold-constrained adaptive search demonstrates why reconstruction-error rejection is categorized as demonstrably weak |
| N-Gram language model | — | 0.393 | In-vocabulary contextual injection reduced adaptive robustness to approximately 0.368 |
| GAN discriminator | 0.500 | 0.498 | DP-SGD ($C=1.0$, $\sigma=1.1$) produced a gain of **-0.00**; membership inference was already at chance |
| Diffusion model | 0.500 | 0.491 | DP-SGD ($C=1.0$, $\sigma=1.0$) produced a gain of **-0.01**; membership inference was already at chance |
| LoRA / PEFT | 0.000 | 0.000 | Fine-Pruning at 30% prune **did not remove the backdoor**; the trigger still fired after pruning and clean fine-tuning |
| Mamba / SSM | — | 0.731 | Adversarial training produced graceful degradation under the evaluated perturbation |

These values are executed run outputs, not universal guarantees. Re-running training can produce different numerical results.

---

## Adaptive-Attack Evaluation

Every defense cell contains an adaptive check appropriate to the defended system. Examples include:

- crafting PGD directly against an adversarially trained classifier;
- recomputing perturbations against a defended decision boundary;
- increasing perturbation magnitude beyond the training, augmentation, or smoothing range;
- fitting a new membership-inference threshold to a defended generative model;
- constructing a threshold-aware evasion attack against anomaly rejection;
- increasing the fraction of poisoned reward observations;
- applying subtle parameter changes that preserve tensor shape while violating stored checksums;
- replacing an out-of-vocabulary token attack with an in-vocabulary contextual attack; and
- attacking the defended hybrid quantum-classical model with stronger multi-step PGD.

This distinction is essential: improvement against an attack generated for the undefended model does not by itself establish robustness.

---

## Interpreting the Results

The level and the measured outcome should always be read together.

- **Gold Standard + successful adaptive result:** the defense family is well established and the evaluated implementation retained an advantage under the tested adaptive attack.
- **Gold Standard + failed adaptive result:** the defense family remains well established, but this implementation, training budget, or threat-model coverage was insufficient.
- **Engineering + successful result:** integrity, provenance, or validation controls correctly prevented unauthorized parameter or state modification.
- **Heuristic + successful original result:** the mitigation may stop a narrow attack but should not be presented as general robustness.
- **Demonstrably Weak:** the notebook intentionally shows why detection or rejection alone can be bypassed by an adaptive adversary.

No defense level should be interpreted as a formal certification unless the specific experiment actually computes and reports a valid certificate.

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

Each reference includes either a DOI link or, where no DOI is assigned, an authoritative publication or preprint URL.

| Topic | Reference | DOI or Authoritative URL |
|---|---|---|
| Adversarial training | Madry, Makelov, Schmidt, Tsipras, and Vladu, *Towards Deep Learning Models Resistant to Adversarial Attacks*, ICLR 2018 | [OpenReview](https://openreview.net/forum?id=rJzIBfZAb) |
| Randomized smoothing | Cohen, Rosenfeld, and Kolter, *Certified Adversarial Robustness via Randomized Smoothing*, ICML 2019 | [PMLR publication page](https://proceedings.mlr.press/v97/cohen19c.html) |
| Data poisoning and adversarial ML | Biggio and Roli, *Wild Patterns: Ten Years After the Rise of Adversarial Machine Learning*, Pattern Recognition, 2018 | [https://doi.org/10.1016/j.patcog.2018.07.023](https://doi.org/10.1016/j.patcog.2018.07.023) |
| Adaptive defense evaluation | Carlini, Athalye, Papernot, et al., *On Evaluating Adversarial Robustness*, 2019 | [arXiv:1902.06705](https://arxiv.org/abs/1902.06705) |
| Differential privacy | Abadi, Chu, Goodfellow, et al., *Deep Learning with Differential Privacy*, ACM CCS 2016 | [https://doi.org/10.1145/2976749.2978318](https://doi.org/10.1145/2976749.2978318) |
| Fine-Pruning | Liu, Dolan-Gavitt, and Garg, *Fine-Pruning: Defending Against Backdooring Attacks on Deep Neural Networks*, RAID 2018 | [https://doi.org/10.1007/978-3-030-00470-5_13](https://doi.org/10.1007/978-3-030-00470-5_13) |
| Quantum adversarial ML | Lu, Duan, and Deng, *Quantum Adversarial Machine Learning*, Physical Review Research, 2020 | [https://doi.org/10.1103/PhysRevResearch.2.033212](https://doi.org/10.1103/PhysRevResearch.2.033212) |
| Quantum adversarial training and benchmarking | West, Erfani, Leckie, Sevior, Hollenberg, and Usman, *Benchmarking Adversarially Robust Quantum Machine Learning at Scale*, Physical Review Research, 2023 | [https://doi.org/10.1103/PhysRevResearch.5.023186](https://doi.org/10.1103/PhysRevResearch.5.023186) |
| Quantum adversarial ML survey | Razavi-Far, Meymani, Mahmoudinia, et al., *Quantum Adversarial Machine Learning: From Classical Adaptations to Quantum-Native Methods*, Artificial Intelligence Review, 2026 | [https://doi.org/10.1007/s10462-026-11578-7](https://doi.org/10.1007/s10462-026-11578-7) |
| Cryptographic hashing | NIST, *FIPS 180-4: Secure Hash Standard* | [https://doi.org/10.6028/NIST.FIPS.180-4](https://doi.org/10.6028/NIST.FIPS.180-4) |

---

**Topics:** `adversarial-defenses` `adversarial-training` `machine-learning-security` `adaptive-attacks` `randomized-smoothing` `differential-privacy` `data-sanitization` `model-integrity` `model-hardening` `tensorflow` `pytorch` `pennylane` `quantum-machine-learning` `huggingface` `peft` `lora` `mamba` `ai-security` `red-team` `blue-team` `mlsecops` `cybersecurity` `educational`
