# Computational neuroscience Binder template

Estimate the firing rate of a synthetic spike train in [the example notebook](notebooks/spike-train.ipynb). The example runs without external data.

## Run locally

From the repository root, run:

```sh
conda env create -f binder/environment.yml
conda activate neuro-binder
jupyter lab notebooks/spike-train.ipynb
```

Choose **Run → Run All Cells** to generate the spike raster and calculate the mean firing rate.

## Run on Binder

[Launch the example in JupyterLab](https://mybinder.org/v2/gh/marronyao/Binder_Template/main?urlpath=lab/tree/notebooks/spike-train.ipynb). The public mybinder.org service requires a public repository. If you copy this template, update the owner, repository and branch in the launch link. Download any work you want to keep before the session ends.

## Project layout

| Directory | Contents |
| --- | --- |
| `binder/` | Conda environment used by Binder and local installations |
| `notebooks/` | Exploratory analyses and worked examples |
| `src/` | Reusable Python modules |
| `data/` | Small datasets suitable for distribution |
| `figures/` | Exported plots |
| `tests/` | Tests for analysis and simulation code |

## Python libraries

Use Brian2 for spiking neuron models, Neo and quantities for electrophysiology data with physical units, and Elephant for spike-train analysis. NumPy, SciPy, pandas, Matplotlib and scikit-learn support numerical analysis, plotting and modelling.

Released under the [MIT licence](LICENSE).
