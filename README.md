# Data for “Optimal Navigation in Stochastic and Disordered Gridworlds”

This repository contains the dynamic-programming data underlying selected numerical results shown in the PRL submission:

**Optimal Navigation in Stochastic and Disordered Gridworlds**  
Kévin Bilaï Biloa and Olivier Pierre-Louis

The repository provides compressed NumPy arrays (`.npz`) for the local density of optimal-policy change, denoted  
$\rho_{\bar{s}s}$, and for the fixed-number disorder ensemble, denoted  
$\hat{\rho}_{\bar{s}s}$.

The simulation source code is not included. The purpose of this repository is to make available the DP-derived numerical data used to generate the plotted maps and curves.

Analytical/CLT curves and maps shown in the figure are not included as data files, since they are computed directly from the analytical expressions described in the manuscript.

## Contents

```text
PRL_reviewer_data/
├── README.md
├── metadata.json
└── data/
    ├── panel_a_maps.npz
    ├── panel_b_curves.npz
    └── panel_c_curves.npz
```

## Model and parameters

The data correspond to a square lattice of size $65 \times 65$, with a centered target site and four possible control actions.

The trap strength is parameterized by

$$
R = \beta N + 1,
$$

where $N = 65^2$. The force amplitude is reported as $Fd/k_B T$.

## File descriptions

### `data/panel_a_maps.npz`

Contains the DP maps used in panel (a).

Main arrays:

- `rho_dp_maps`: DP maps of $\rho_{\bar{s}s}$.
  Shape: `(n_concentrations, n_force_values, size, size)`.
- `concentrations`: disorder concentrations $c_d$ shown in panel (a).
- `ft_values`: force amplitudes $Fd/k_B T$ shown in panel (a).
- `beta_dp`, `R_dp`: trap-strength parameters used for the DP maps.
- `beta_clt`, `R_clt`: trap-strength parameters used for the CLT column shown in the figure. The CLT data themselves are not exported.
- `size`: lattice size.
- `n_actions`: number of control actions.
- `target`: target-site coordinates.

The CLT column shown in the figure is not included in this file.

### `data/panel_b_curves.npz`

Contains the DP curves used in panel (b), including the inset.

Main arrays:

- `concentrations`: concentration values $c_d$.
- `rho_dp`: DP values of $\rho_{\bar{s}s}$.
  Shape: `(n_beta, n_force_values, n_concentrations)`.
- `nd_values`: fixed numbers of defects $n_d$.
- `nd_over_N`: normalized fixed numbers of defects $n_d/N$.
- `rho_hat_dp`: DP values of $\hat{\rho}_{\bar{s}s}$.
  Shape: `(n_beta, n_force_values, n_nd_values)`.
- `beta_values`, `R_values`: trap-strength parameters.
- `ft_values`: force amplitudes.
- `position_main`: lattice site used for the main curves.
- `position_inset`: lattice site used for the inset curves.
- `size`: lattice size.
- `n_actions`: number of control actions.
- `target`: target-site coordinates.

### `data/panel_c_curves.npz`

Contains the DP curves used in panel (c), including the inset.

Main arrays:

- `concentrations`: concentration values $c_d$.
- `rho_dp`: DP values of $\rho_{\bar{s}s}$.
  Shape: `(n_beta, n_concentrations)`.
- `nd_values`: fixed numbers of defects $n_d$.
- `nd_over_N`: normalized fixed numbers of defects $n_d/N$.
- `rho_hat_dp`: DP values of $\hat{\rho}_{\bar{s}s}$.
  Shape: `(n_beta, n_nd_values)`.
- `beta_values`, `R_values`: trap-strength parameters.
- `ft`: force amplitude used in panel (c).
- `position`: lattice site used for the curves.
- `size`: lattice size.
- `n_actions`: number of control actions.
- `target`: target-site coordinates.

The dashed CLT curves and dotted guide shown in panel (c) are not included as exported data.