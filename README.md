# CPSC 4110 Project Proposal: Quantum Prisoners Dilemma
 Escaping the prisoner’s dilemma with a quantum strategy.

**Authors:** Sabastien Yu, Hunter Secretan  
**Date:** November 20, 2026

## Overview
Eisert, Wilkens, and Lewenstein's claim on the "Prisoner's Dilemma" follows, "this game ceases to pose a dilemma if quantum strategies are allowed for" (Eisert et al., 1999, p. 3077).  
The posed question: Does the quantum strategy Q still beat defection on the IBM device at full entanglement (γ = π/2)? And if not, what is the noise threshold that breaks it?   
Our goal is to test if the Eisert-Wilkens-Lewenstein (EWL) scheme holds against real hardware.
The EWL scheme predicts that (Q, Q) is an equilibreum with a payoff of (3, 3), and choosing QD holds the payoff (5, 0).   

<dl>
    <dd>We will use an IBM quantum computer to test the numeric dichotomy between theory (EWL scheme) and the simulated products (hardware tested).</dd>
    <dd>This test will measure how close real Qbits come to the theory, noise level depolarization, and the error in γ where Q is no longer the best choice. </dd> 
</dl>


## Background

In the classical prisoner’s dilemma each player chooses to cooperate (C) or defect (D). With
payoffs (3, 3) for CC, (0, 5) for CD, (5, 0) for DC and (1, 1) for DD, defecting is the best reply to everything,
so both defect and both get 1, although both cooperating would give each 3

In the EWL scheme each player owns one Qbit. 
$$
A \space gate \space \space J(\gamma) = \exp\!\left(i\gamma\, D \otimes D / 2\right), \qquad
with \space \space          D = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix},
$$
<!-- ^I love LaTeX syntax so much (this was a pain to figure out) -->

entangles the two Qbits. Each player then applies a one-Qbit strategy 𝑈(𝜃, 𝜙), the gate 𝐽† is applied, and the Qbits are measured. The payoff is the expected payoff over the four outcomes. At full entanglement (𝛾 = 𝜋/2) a new quantum strategy 𝑄 = 𝑈(0, 𝜋/2) appears. Both players choosing 𝑄 is an equilibrium with payoff (3, 3). The dilemma is resolved.

## P

$$ D = iY D⊗D $$
$$ Q = e^{i𝛾\frac{D⊗D}{2}} ⊗ $$

| Pair (Alice, Bob) | Payoff |
| --- | --- |  
| (Q, Q) | (3, 3) |
| (Q, D) | (5, 0) |
| (D, Q) | (0, 5) |
| (D, D) | (1, 1) |
| (C, Q) | (1, 1) |

## Hardware
We take the EWL classical circuit

## References

- Benjamin, S. C., & Hayden, P. M. (2001). Comment on "Quantum games and quantum strategies." *Physical Review Letters*, 87(6), 069801.
- Eisert, J., Wilkens, M., & Lewenstein, M. (1999). Quantum games and quantum strategies. *Physical Review Letters*, 83(15), 3077–3080.
- Flood, M. M. (1958). Some experimental games. *Management Science*, 5(1), 5–26.
- Nash, J. F. (1950). Equilibrium points in n-person games. *Proceedings of the National Academy of Sciences*, 36(1), 48–49.
- Nielsen, M. A., & Chuang, I. L. (2010). *Quantum computation and quantum information* (10th anniversary ed.). Cambridge University Press.
- von Neumann, J. (1928). Zur Theorie der Gesellschaftsspiele. *Mathematische Annalen*, 100, 295–320.
