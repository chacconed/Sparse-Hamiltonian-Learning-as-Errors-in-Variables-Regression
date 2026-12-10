# Sparse Hamiltonian Learning as Errors-in-Variables Regression

Course project for **IE 566 Optimization for Big Data**, University of Tennessee Knoxville.
Author: Jishnu Mahmud (jmahmud@vols.utk.edu)

This project learns which interactions drive a small quantum device, and how strong they are, from simulated finite-shot measurements. The Heisenberg equation of motion, integrated over time, turns the nonlinear learning problem into a sparse linear regression. Both sides of that regression are built from noisy shot averages, so it is an errors-in-variables problem. We correct the Gram matrix for the known shot noise (CoCoLasso) and solve the resulting ℓ1-regularized problem with FISTA along a warm-started regularization path.

## The idea in four steps

1. **Model.** The unknown Hamiltonian is a sparse combination of Pauli strings,
   H(θ) = Σ_j θ_j P_j, over a dictionary of all one-qubit terms and all nearest-neighbour two-qubit terms on an open chain (p = 3n + 9(n−1), so p = 39 for n = 4).
2. **Linearize.** The Heisenberg equation gives d⟨O⟩/dt = Σ_j θ_j c_jO ⟨Q_jO⟩ with c_jO = ±2. Integrating from 0 to t gives an exact identity that is linear in θ:
   ⟨O⟩(t) − ⟨O⟩(0) = Σ_j θ_j c_jO ∫₀ᵗ ⟨Q_jO⟩(τ) dτ.
   Measuring the dictionary strings themselves supplies every Q_jO that is needed.
3. **Account for noise.** Each expectation value is a shot average with variance (1 − q²)/N_s, which can be estimated from the same shots. Both the response y and the design matrix X̂ are noisy, so E[X̂ᵀX̂] = XᵀX + D. That extra diagonal term shrinks least squares and the Lasso toward zero.
4. **Learn.** CoCoLasso subtracts the estimated D from the Gram matrix and clips negative eigenvalues. FISTA then solves the ℓ1 problem on a path of 30 penalties, the penalty is chosen on held-out initial states (λ_min or the one-standard-error rule λ_1se), and the selected terms are refitted without the penalty.

## Main results

These are from simulated chains of four qubits with 39 candidate terms and 6 true terms.

- At λ_min, CoCoLasso lowers the coefficient error of the Lasso by **15%** at 10 shots per expectation value, by 13% at 30 shots and by 7% at 100 shots. The benefit fades to about 2% once the design noise falls below about one percent of the signal.
- The correction reduces the shrinkage (attenuation) of the true coefficients when shots are scarce.
- The rule used to choose λ affects support recovery more than the correction does. The one-standard-error rule with a refit cuts false terms from 10–16 to 3–5.
- A reference estimator that knows the noiseless design is still 26–40% more accurate, so the correction closes only part of the gap.
- Each regularization path of 30 penalties is solved in under half a second.

Full numbers, figures and discussion are in the report.

## Repository contents

| Path | What it is |
|---|---|
| `sparse_hamiltonian_learning.ipynb` | All code: simulator, regression builder, solvers, experiments and figures |
| `report/` | The project report (LaTeX source, figures and PDF) |
| `README.md` | This file |

### Notebook sections

1. Pauli algebra and the candidate dictionary
2. States, exact dynamics and finite-shot sampling
3. Integrated Heisenberg regression rows, with the variance of every entry
4. Optimization: FISTA on the Gram form and the PSD projection for the corrected Gram matrix
5. Evaluation metrics (support F1, relative error, attenuation, test RMSE)
6. Sanity checks (identity residual, agreement with PennyLane, agreement of FISTA with CVXPY)
7. One trial, end to end
8. Experiment E1: shot-budget sweep, n = 4, N_s ∈ {10, 30, 100, 300, 1000, 3000}, 30 trials each
9. Experiment E2: system size, n = 3, 4, 5, N_s = 30, 20 trials each
10. Experiment E3: one fixed Hamiltonian with two weak terms
11. Takeaways

## Running the code

The notebook was developed with Python 3.13.

```bash
python -m venv .venv
source .venv/bin/activate          # on Windows: .venv\Scripts\activate
pip install numpy scipy matplotlib jupyter pennylane cvxpy
jupyter notebook sparse_hamiltonian_learning.ipynb
```

Run the cells from top to bottom. PennyLane and CVXPY are used only in the sanity-check section, to verify the simulator and the FISTA solver. The core method needs only NumPy, SciPy and Matplotlib. All random draws use fixed NumPy seeds, so the results reproduce.

## Assumptions and limitations

- The dynamics are unitary and time independent, with no decoherence and no state-preparation or measurement errors.
- Every Pauli expectation value at every time is estimated from its own independent shots.
- The initial states are known product states, and the dictionary contains every true term.
- The method is shot-noise limited. It needs a total evolution time of order ε⁻² for precision ε, whereas protocols with coherent control reach the Heisenberg limit ε⁻¹.
- Choosing λ on held-out states requires classical simulation, which limits this study to a few qubits.

## Future directions

- Measure commuting strings together or use classical shadows, then correct with the full noise covariance.
- Allocate a fixed shot budget across states, times and measurement bases.
- Use stability selection to remove the remaining false terms.
- Extend the integrated identity to dissipative (Lindblad) terms.

## Key references

- A. Datta and H. Zou, *CoCoLasso for high-dimensional error-in-variables regression*, Annals of Statistics (2017).
- A. Beck and M. Teboulle, *A fast iterative shrinkage-thresholding algorithm for linear inverse problems*, SIAM J. Imaging Sciences (2009).
- T. Olsacher et al., *Hamiltonian and Liouvillian learning in weakly-dissipative quantum many-body systems*, Quantum Sci. Technol. (2025).
- H. Schaeffer and S. G. McCalla, *Sparse model selection via integral terms*, Phys. Rev. E (2017).
- R. J. Carroll et al., *Measurement Error in Nonlinear Models*, CRC (2006).

The full bibliography is in the report.
