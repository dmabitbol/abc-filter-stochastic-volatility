# ABC Filter for Stochastic Volatility (TGA-SV)

Implementation, validation, and parameter estimation for the **TGA-SV** (*Threshold Generalized Asymmetric Stochastic Volatility*) model proposed by:

> Mao, X., Czellar, V., Ruiz, E., & Veiga, H. (2016). *Asymmetric Stochastic Volatility Models: Properties and ABC Filter-based Maximum Likelihood Estimation*.

This repository provides model simulation, an ABC (*Approximate Bayesian Computation*) particle filter with multinomial and continuous (Malik-Pitt) resampling, approximate maximum likelihood estimation, comparisons with alternative estimation methods (Bootstrap Particle Filter MLE and PMMH), and S&P 500 historical data preparation.

## Note for Professor Chopin: 

For the assessment of this project, please focus on notebooks paper_model.ipynb 03_bootstrap_pf_mle.ipynb, 04_pmmh.ipynb, and 05_method_comparison.ipynb in the notebooks/ directory. These constitute our submission. The remaining notebooks are supplementary material.

---

## Project Structure

```text
abc-filter-stochastic-volatility/
├── prepare_sp500_data.py          # Downloads and prepares S&P 500 log-returns via Yahoo Finance
├── requirements.txt               # Python dependencies
├── README.md                      # Project documentation
├── src/
│   ├── simulate_tga_sv.py         # TGA-SV model simulation (N(0,1) or GED innovations)
│   ├── abc_filter.py              # ABC particle filter for log-likelihood approximation
│   └── estimate_parameters.py     # Parameter estimation via ABC log-likelihood maximization
├── notebooks/
│   ├── 01_tga_sv_simulation_validation.ipynb  # Validation of simulated TGA-SV data
│   ├── 02_abc_filter_validation.ipynb         # Validation of ABC filter on latent volatility recovery
│   ├── 03_bootstrap_pf_mle.ipynb              # Bootstrap Particle Filter + MLE estimation
│   ├── 04_pmmh.ipynb                          # Bayesian estimation via PMMH (Particle Marginal Metropolis-Hastings)
│   ├── 05_method_comparison.ipynb             # Direct comparison of ABC-MLE, Bootstrap PF MLE, and PMMH
│   └── paper_model.ipynb                      # Reproduction of paper experiments (using `particles`)
├── tests/
│   └── test_estimate_parameters.py            # Unit tests for parameter estimation
└── results/
    └── parameter_estimates*.csv               # Saved parameter estimates and optimization histories
```

> **Note:** The `data/` directory (for S&P 500 CSV files) and `figures/` are ignored by Git (`.gitignore`) and generated locally when running the scripts and notebooks.

---

## Libraries and Installation

All dependencies are listed in [`requirements.txt`](requirements.txt):

- **Scientific computing & plotting:** `numpy`, `scipy`, `pandas`, `matplotlib`
- **Financial data & particle filtering:** `yfinance`, `particles`
- **Notebooks:** `jupyter`, `ipykernel`
- **Testing:** `pytest`

### Environment Setup

It is recommended to create a virtual environment before installing the packages:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

If using [`uv`](https://docs.astral.sh/uv/):

```bash
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

---

## Usage

Run all commands below from the repository root.

### 1. Prepare S&P 500 Data

Downloads S&P 500 Adjusted Close prices from Yahoo Finance and computes percentage log-returns (`data/sp500_full.csv`, `data/sp500_in_sample.csv`, and `data/sp500_out_of_sample.csv`):

```bash
python prepare_sp500_data.py
```

### 2. Simulate Data and Run the ABC Filter

The modules in `src/` can be run directly from the CLI:

```bash
# Simulate a TGA-SV series
python src/simulate_tga_sv.py

# Evaluate the log-likelihood with the ABC filter
python src/abc_filter.py --help
```

### 3. Estimate Model Parameters

Estimates the parameter vector $\theta = (\mu, \phi, \alpha, \gamma_1, \gamma_2, \sigma_\eta^2)$ by maximizing the ABC log-likelihood with continuous Malik-Pitt resampling:

```bash
# Normal innovations (default)
python src/estimate_parameters.py --csv data/sp500_in_sample.csv

# GED innovations with shape parameter nu estimation and multiple seeds
python src/estimate_parameters.py --csv data/sp500_in_sample.csv --dist ged --estimate-nu --repeats 10
```

### 4. Run Tests

```bash
python -m unittest discover -s tests -v
```

Or using `pytest`:

```bash
pytest -v
```

### 5. Run the Notebooks

Start Jupyter from the repository root:

```bash
jupyter notebook
```

---

## Notebooks

The `notebooks/` directory walks through model validation, ABC filtering, alternative estimation methods, and paper reproduction:

1. **[`01_tga_sv_simulation_validation.ipynb`](notebooks/01_tga_sv_simulation_validation.ipynb)** — *TGA-SV Simulation Validation*  
   Validates the simulated TGA-SV data against the paper's baseline parameters: checks innovation moments ($E[\epsilon_t] \approx 0$, $\mathrm{Var}(\epsilon_t) \approx 1$), volatility clustering (ACF of returns vs. $|y_t|$ and $y_t^2$), latent log-volatility persistence ($\phi$), and the asymmetric TGA response function $f(\epsilon_t)$.

2. **[`02_abc_filter_validation.ipynb`](notebooks/02_abc_filter_validation.ipynb)** — *ABC Filter Validation on Simulated TGA-SV Data*  
   Evaluates the ABC particle filter on simulated returns $y_{1:T}$ at the true parameter vector $\theta_0$. Inspects Effective Sample Size (ESS), adaptive plug-in bandwidths, log-likelihood increments, recovery of the latent log-volatility $h_t$, and Monte Carlo variability across seeds and particle counts $N$.. **[`paper_model.ipynb`](notebooks/paper_model.ipynb)** — *Paper Reproduction (`particles`)*  


3. **[`03_bootstrap_pf_mle.ipynb`](notebooks/03_bootstrap_pf_mle.ipynb)** — *Bootstrap Particle Filter + Maximum Likelihood*  
   Implements an alternative frequentist estimator using a standard bootstrap particle filter. Walks through the filtering steps, compares resampling schemes (multinomial, systematic, and continuous Malik-Pitt), analyzes log-likelihood noise vs. $N$, computes MLE fits with standard errors, and runs a Monte Carlo study across multiple datasets.

4. **[`04_pmmh.ipynb`](notebooks/04_pmmh.ipynb)** — *Particle Marginal Metropolis-Hastings (PMMH)*  
   Implements Bayesian parameter estimation for the same simulated TGA-SV dataset using unbiased systematic-resampling particle filter likelihoods. Covers particle-count selection, pilot-chain proposal tuning, multi-chain runs from dispersed starts, convergence diagnostics (trace plots, split $\hat{R}$, ESS), posterior distributions, and a direct comparison against MLE.

5. **[`05_method_comparison.ipynb`](notebooks/05_method_comparison.ipynb)** — *Method Comparison (ABC-MLE vs. Bootstrap PF MLE vs. PMMH)*  
   Compares all three methods on the same simulated ($T=500$) and S&P 500 ($T=2519$) datasets: likelihood smoothness & variance vs. $N$, 10-run Monte Carlo variability against PMMH credible intervals, runtime, and pros/cons.

6. **[`paper_model.ipynb`](notebooks/paper_model.ipynb)** — *Paper Reproduction (`particles`)*  
   Reproduces results from Mao et al. (2016) on S&P 500 returns and nested GA-SV specifications (E-SV, A-ARSV, ARSV, TGA-SV) using the `particles` library and continuous resampling. *(Includes an optional Google Colab Drive cell at the top.)*
