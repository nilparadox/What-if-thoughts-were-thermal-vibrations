[![Paper PDF](https://img.shields.io/badge/View-Paper-blue)](./osci.pdf)

# 🧠 Neural Entropy Oscillator
**When the brain’s entropy breathes in rhythm.**

Author: [Nilanjan Panda](mailto:npanda@iitb.ac.in)  
Department of Energy Science and Engineering, IIT Bombay  

---

## 🌌 Overview
The **Neural Entropy Oscillator (NEO)** models how energy, neural activity, and information entropy interact to produce rhythmic brain-like oscillations.  
It treats thought as an *entropy-breathing mode* — where information uncertainty rises and falls in tandem with energy and activation.

This repository reproduces and visualizes the dynamics of this system as a **minimal physics model of consciousness**.

---

## 🧮 Model Summary

We couple three state variables:
- \(x(t)\): mean neural activity (0–1 scale)
- \(S(t)\): information entropy of firing patterns
- \(E(t)\): available metabolic energy

They evolve via:

\[
\frac{dx}{dt} = -a x + b E - c S
\]
\[
\frac{dS}{dt} = \alpha x(1-x) - \beta S
\]
\[
\frac{dE}{dt} = \gamma (E_0 - E) - \delta x
\]

Where:
- \(a, b, c\) control decay, excitation, and entropy feedback
- \(\alpha, \beta\) define entropy injection and stabilization
- \(\gamma, \delta\) govern energy recovery and cost

The system generates **limit cycles** representing rhythmic regulation of information flow.

---

## 🧠 Physical Interpretation

| Variable | Meaning | Analogy |
|-----------|----------|----------|
| \(x(t)\) | Neural firing rate | Electrical activity |
| \(S(t)\) | Information entropy | Uncertainty / chaos |
| \(E(t)\) | Metabolic energy | ATP / glucose supply |

Entropy grows when activity becomes unpredictable, then suppresses further firing — creating a feedback loop that stabilizes cognition.

---

## 📊 Outputs
The code produces three main figures:

1. **`state_value.png`**  
   - Time evolution of neural activity, entropy, and energy.  
   - Shows coupled oscillations that converge into rhythmic equilibrium.

2. **`phase.png`**  
   - Phase portrait (S vs x) showing a **limit cycle attractor** — the “entropy breathing loop.”

3. **`spectrum.png`**  
   - Power spectrum of \(S(t)\), revealing the **dominant entropy oscillation frequency** (~0.10 Hz in this simulation).

---

## 🧪 Run the Simulation

```bash
pip install numpy matplotlib
python neural_entropy_oscillator.ipynb
