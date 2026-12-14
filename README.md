# Dissipative SIDM analysis

These Jupyter notebooks form the basis of the analysis presented in [Roy, Nadler (2026)](https://arxiv.org/abs/2612.15647). Specifically, they explore how weak dissipation accelerates gravothermal core collapse in self-interacting dark matter (SIDM) halos. They compare three cooling models: fixed energy loss (FEL), dark-fermion bremsstrahlung, and atomic dark matter (ADM). The analysis spans cooling curves, collapse times in isolated halo simulations, and the fraction of core-collapsed subhalos in a Milky Way–mass host. Some notebookes are purely theoretical and require no input simulations while others do require fluid simulations which can be downloaded online at [this Zenodo record](https://zenodo.org/records/24326315). The fluid simulation code is online at [this GitHub repository](https://github.com/sandipmroy/gravothermal_dissipative). All figures in [Roy, Nadler (2026)](https://arxiv.org/abs/2612.15647) can be reproduced using these notebooks and the simulation data. 

## Notebooks

| Notebook | What it does | Inputs |
| --- | --- | --- |
| [`dsidm_parameter_space.ipynb`](dsidm_parameter_space.ipynb) | Compares model cooling curves, cooling and relaxation times relative to the dynamical time, and the ratio of dissipative cooling to conductive heat loss. | Self-contained (no external inputs required) |
| [`analysis_script.ipynb`](analysis_scipt.ipynb) | Inspects initial conditions and the evolution of gravothermal fluid simulations. Reads collapse times from parameter sweeps and compares the simulated dissipative-to-elastic collapse-time ratios with the cooling-curve prediction, including residuals. | Simulation output files from the gravothermal fluid solver. |
| [`dissipative_sashimi_analysis.ipynb`](dissipative_sashimi_analysis.ipynb) | Computes collapse-time ratios for the three cooling models and applies them to a weighted SASHIMI-SIDM subhalo population. Compares the elastic and dissipative core-collapse fractions as a function of present-day subhalo mass. | Self-contained (although relies on SASHIMI-SIDM code). |

Note, like most of my projects, the naming convention for the simulations is a little strange. The fluid output tags use `sidm` for the FEL model, `fermion` for dark fermion model, and `adm` for dark atomic model. In the cooling functions I wrote and for some plot labels, FEL also appears as `Heuristic`. Most of these strange naming conventions are historical (this project has been cooking for a while). 

## Setup

These notebooks require the following packages to run (note that the Python version doesn't need to be 3.10 but that's what I used).

```sh
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab 'numpy<2' scipy matplotlib numexpr tqdm
jupyter lab
```

Note that there is an optional animation cell in `analysis_scipt.ipynb` also needs `ffmpeg` on your PATH. Skip that cell when generating static plots.

## Running the analysis

If you want to reproduce the analysis from [Roy, Nadler (2026)](https://arxiv.org/abs/2612.15647), the following broad steps are what I recommend (although I encourage you to play around! I'm sure you'll find things I didn't and I'd love to hear about it):

1. **Cooling curves and parameter space.** Start with `dsidm_parameter_space.ipynb`. Run the utility definitions, then the cooling-curve sections. Play around with `Mplot`, `cplot`, or the chosen evaluation radius to explore a different NFW halo, or maybe extend the analysis to different halo profiles altogether.
2. **Gravothermal simulation comparisons.** In `analysis_script.ipynb`, run the imports and helper definitions first. Set each `results_dir` used by the sections you want to run, and set `ic_directory` if you want the initial-condition plots. The notebook defaults to the original Expanse output directory which you'll need to change (including you, future Sandip). Set `tag` for individual runs and match the `sigma_diss_list` and `vloss_list` grids to the files you have. The sweep cells use the time in each run's final snapshot as its collapse time, so use runs that reached core collapse. This is where the main plots in the paper comparing the theoretical framework to the simulations come from. Feel free to explore different frameworks (again, would love to hear about it!).
3. **Subhalo collapse fractions.** In `dissipative_sashimi_analysis.ipynb`, run the class and cooling-function definitions, compute the three 201 × 201 collapse-time ratio grids, and build the interpolators before running the subhalo analysis. The grid calculation can take time. The baseline example uses SASHIMI-SIDM Model IV and a host mass of $10^{12}\,M_\odot$. The notebook evaluates the dissipation correction using each subhalo's present-day maximum circular velocity, rescales the elastic collapse clock by dividing by the dissipative-to-elastic collapse-time ratio, and counts subhalos with a rescaled clock greater than one. The interpolators require both the log cross-section ratio and log velocity ratio to fall within the grid. You can definitely play around with the SIDM model parameters used in the cells and explore different choices for dissipative and elastic SIDM physics.

To export figures, update the output path in the relevant plotting cell and set `savefig_bool = True`. Create the destination directory first.

## Gravothermal fluid simulations

The fluid simulation files can be accessed at [this Zenodo record](https://zenodo.org/records/24326315) while the simulation code can be found at [this GitHub repository](https://github.com/sandipmroy/gravothermal_dissipative). The analysis code has hardcoded file locations, so those will need to be changed to wherever you place the simulation files on your local system.

## SASHIMI-SIDM

The `dissipative_sashimi_analysis.ipynb` notebook uses code from the [SASHIMI-SIDM github repo](https://github.com/shinichiroando/sashimi-si). The baseline semi-analytic framework is described in [arXiv:2403.16633](https://arxiv.org/abs/2403.16633).
