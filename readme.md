# A Physics-Informed Digital Twin of an ACL Scaffold Analogue: Which Loading Protocols Make Hidden Stiffness and Damping Identifiable?

After ACL surgery, there's no direct way to measure how stiff the healing graft is. This project models a healing ACL scaffold as a spring–mass–damper whose stiffness and damping change as it recovers, and asks which loading test lets you recover those hidden properties from measured force and displacement. In simulation, stiffness was easy to recover under every test, but damping depended on the test: a slow ramp was 13–17 times worse than the best test, and force-sensor noise mattered more than displacement noise.

## Model

```
m x'' + c(t) x' + k(t) x = F(t)
k(t) = k_min + (k_max - k_min) q(t)
c(t) = c_min + (c_max - c_min) q(t)
dq/dt = alpha (1 - q)
```

The unknowns are `k_min`, `c_min` and `alpha` (and `k_max` in experiment E7). Data are generated with an adaptive Runge–Kutta solver (DOP853) and fitted by least squares with an explicit central-difference solver.

## Repository layout

```
identifiability_study.py   all experiments (E0–E7), writes results/
make_figures.py            makes Fig. 1 and Fig. 2 from results/, writes fig/
requirements.txt
results/                   output tables used in the paper
fig/                       Fig. 1 and Fig. 2 (PDF and PNG)
original_code/             original forward model + least-squares notebook
pinn/                      PINN experiment launcher (Section 5.6, Table 4)
```

## Reproducing the paper

```
pip install -r requirements.txt
python identifiability_study.py
python make_figures.py
```

The study takes about 8–10 minutes on a laptop CPU with numba installed. Every run uses fixed random seeds, so the regenerated `results/` match the committed files exactly.

| Paper item | Experiment | Result file |
|---|---|---|
| Fig. 1d (solver convergence) | E0 | `E0_convergence.csv` |
| Table 1, Fig. 2a (protocol comparison) | E1 | `E1_main.csv`, `E1_estimates.npz` |
| Table 2, rows 1–2 (same vs independent data solver) | E2 | `E2_inverse_crime.csv` |
| Table 2, equal peak / equal RMS force | E3 | `E3_equal_size.csv` |
| Fig. 2b (noise sweeps) | E4 | `E4_noise_sweep.csv` |
| Table 2, parameter sets B and C | E5 | `E5_param_sets.csv` |
| Table 3 left, Fig. 2c (wrong `k_max`) | E6 | `E6_kmax.csv` |
| Table 2 last row, Table 3 right (`k_max` estimated) | E7 | `E7_kmax_estimated.csv` |

All conditions use 200 noise realisations, with displacement noise of 2 mm and load-cell noise of 0.05 N unless stated otherwise.

## Original code

`original_code/acl_digital_twin_master.py` is the original forward model and least-squares notebook (exported from Colab) that the study is built on. `identifiability_study.py` reproduces its solver exactly when run with the Euler `q` update and point-sampled force (experiment E2).

## PINN

`pinn/start_here_acl_pinn.py` launches the constant-parameter PINN test reported in Table 4. It needs the PINN source files (`models.py`, `simulator.py`, `acquisition.py`, `preprocess.py`, `fit_baseline.py`, `fit_pinn.py`, `evaluate.py`, `run.py`, `config.json`) in a `source/` folder next to it.

## Support and Citation

If you use this codebase or the associated mechanical modelling in your research, please refer to the corresponding academic manuscript detailing the ODE mathematical modeling of these ACL parameter estimation outcomes.
