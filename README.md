# Stellar Luminosity - Regression from First Principles

A from-scratch implementation of linear and polynomial regression (NumPy + gradient descent, no ML libraries), used to model the relationship between stellar mass and luminosity and to think about what training error does and does not tell us about whether a model is valid.

## Project Purpose

This project restarts a technical practice with regression by building it, not by calling a library. It implements a full gradient-descent pipeline - prediction, cost, gradient, and optimizer - then reuses that exact same pipeline to train two models with different input representations:

- A **linear model**: `X = [mass]`
- A **polynomial model** (degree 2): `X = [mass, mass**2]`

The two models are compared on training error, residual patterns, and how they behave when asked to predict outside the range of the observed data (extrapolation), which is used as the basis for a short reflection on the current state and limits of AI more broadly.

## Repository Structure

```
.
├── README.md
└── stellar_luminosity_hands_on.ipynb
```

The notebook contains all of the technical work: data loading, exploratory plots, the regression implementation, training of both models, convergence and cost-landscape visualizations, model comparison, the extrapolation test, and the written AI-reflection section. This README only orients a reader to the repository; it intentionally does not repeat the analysis.

## Requirements

- Python 3.9+
- NumPy
- Matplotlib
- Jupyter Notebook or JupyterLab (to run/re-run the notebook interactively)

No machine learning libraries are used or required - no scikit-learn, statsmodels, TensorFlow, or PyTorch. Every algorithm (prediction, cost, gradient, gradient descent) is implemented directly with NumPy.

## How to Run

1. Clone this repository:
   ```bash
   git clone <this-repo-url>
   cd <this-repo-folder>
   ```
2. Install the dependencies:
   ```bash
   pip install numpy matplotlib jupyter
   ```
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook stellar_luminosity_hands_on.ipynb
   ```
4. Run all cells top to bottom (`Kernel > Restart & Run All`). The notebook has no external dependencies beyond the dataset defined inline in the first code cells, so it runs on its own with no additional downloads.

The notebook is also provided with all outputs already computed and saved, so it can be read directly on GitHub without re-running anything.

## Dataset

A small dataset of 10 (mass, luminosity) pairs, in solar units, loosely based on the real mass-luminosity relation of main-sequence stars. It is meant for practicing regression, not for drawing actual astrophysical conclusions.

## Main Result

| Model | Final Cost `J` | Final MSE |
|---|---|---|
| Linear (`X = [mass]`) | ≈ 9.80 | ≈ 19.59 |
| Polynomial (`X = [mass, mass²]`) | ≈ 0.60 | ≈ 1.20 |

The polynomial model fits the observed data (0.6-2.4 solar masses) much better than the linear model, and its residuals are spread more evenly, without the systematic curved pattern the linear model's residuals show. However, when both models are asked to extrapolate to a mass far outside the training range (5.0 solar masses), their predictions move far apart and neither one is backed by real observations - the polynomial model, in particular, grows much faster outside the range it was fit on.

**Key takeaway:** a lower training error is not, by itself, proof that a model is scientifically valid or that it will generalize. The real test of a regression model is how it behaves on data it was not trained on, and a model's valid range is limited to the range of the data used to train it.

## Technical Constraints

- Only NumPy and Matplotlib are used.
- No `scikit-learn`, `statsmodels`, `TensorFlow`, `PyTorch`, or any auto-fitting/optimization library.
- Prediction, cost, gradient, and gradient descent are all implemented by hand, working directly with arrays (no explicit Python loops over training samples).
