<p align="center"><img src="docs/portfolio-banner.svg" alt="Digit Recognition & Regression — project workflow" width="100%"></p>
<p align="center">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-0f3452?style=for-the-badge">
  <img alt="Classification" src="https://img.shields.io/badge/Classification-0f3452?style=for-the-badge">
  <img alt="Regression" src="https://img.shields.io/badge/Regression-0f3452?style=for-the-badge">
</p>
<p align="center"><a href="#project-navigation"><img alt="Browse project" src="https://img.shields.io/badge/EXPLORE-PROJECT-0f766e?style=for-the-badge"></a> <a href="#original-project-documentation"><img alt="Read documentation" src="https://img.shields.io/badge/READ-DOCUMENTATION-2563eb?style=for-the-badge"></a> <a href="https://github.com/VamshiKrishnaMacha/Hand_Written_Digit_Prediction_Classification_Analysis/issues"><img alt="Issues" src="https://img.shields.io/badge/OPEN-ISSUES-334155?style=for-the-badge"></a></p>

## From problem to solution

<p align="center"><img src="assets/cinematic-storyboard.svg" width="100%" alt="From pixels to statistical decisions. — conceptual three-stage walkthrough"></p>

### The problem

Machine learning requires numerical representations of raw inputs. Images and tabular predictors require different output definitions and validation metrics.

### The solution

The MNIST notebook flattens normalized pixel arrays for multinomial logistic regression. Two separate notebooks apply linear regression to historical housing and salary data, illustrating continuous-target estimation.

### Understand the implementation

| Component | Technical explanation |
|---|---|
| **Classification** | MNIST normalized grayscale inputs, L-BFGS logistic regression. |
| **Regression** | Multiple linear regression and simple OLS-style regression. |
| **Evaluation** | Test accuracy for digits; MAE, MSE and MAPE for regression. |
| **Next** | Regularization, residual diagnostics and leakage-safe preprocessing. Historical Boston housing data has representativeness and ethical concerns. |

<p align="center"><a href="Hand_Written_Digit_Prediction_Classification_Analysis.ipynb"><img alt="Digit notebook" src="https://img.shields.io/badge/Digit%20notebook-0f766e?style=for-the-badge"></a> <a href="Multiple_Linear_Regression.ipynb"><img alt="Regression notebook" src="https://img.shields.io/badge/Regression%20notebook-315ca8?style=for-the-badge"></a></p>

*Pixel glyph and regression curve are conceptual, not notebook outputs.*

---

## Technical case study

<p align="center"><img src="docs/technical-experiment-map.svg" width="100%" alt="Statistical Learning Laboratory: technical experiment map"></p>

Three complementary notebook experiments demonstrate supervised learning from high-dimensional image features to continuous-target regression. The digit notebook uses a classical multinomial logistic regression baseline rather than a CNN.

[Implementation evidence](#implementation-evidence) · [Validation roadmap](#validation-roadmap) · [Browse notebooks](#project-navigation)

### Implementation evidence

| Competency | Notebook evidence |
|---|---|
| **Image representation** | Normalize pixel intensities by 255, flatten images, fit a multinomial logistic regression classifier. |
| **Numerical optimization** | L-BFGS solver with a maximum of 100 iterations; use held-out test predictions and accuracy. |
| **Regression** | Multiple linear regression for the historical Boston housing dataset; simple OLS-style linear regression for salary vs experience. |
| **Model evaluation** | Train/test split (70/30) and MAE, MSE, MAPE for regression notebooks. |

### Validation roadmap

No new scores have been measured. The Boston housing dataset has well-known ethical and representativeness concerns; use it only as a historical teaching example, not a housing decision tool. Suggested extensions: standardized features, regularization, residual diagnostics, confidence intervals, calibration, confusion matrices and leakage-safe evaluation.

### Technical competencies and keywords

Supervised Machine Learning, Multinomial Logistic Regression, MNIST, Image Classification, Numerical Optimization, L-BFGS, Ordinary Least Squares, Multiple Linear Regression, Statistical Learning, Feature Normalization, MAE, MSE, MAPE, scikit-learn, TensorFlow, NumPy, pandas.

---

## Project navigation

Classification · Multiple linear regression · OLS.

[Hand Written Digit Prediction Classification Analysis](Hand_Written_Digit_Prediction_Classification_Analysis.ipynb) · [Multiple Linear Regression](Multiple_Linear_Regression.ipynb) · [Ordinary Least Square Method](Ordinary_Least_Square_Method.ipynb)

```mermaid
flowchart LR
 A["Notebook data"] --> B["Model fitting"] --> C["Analysis"]
```

<details open><summary><b>Repository map — selected files</b></summary>

```text
├── Hand_Written_Digit_Prediction_Classification_Analysis.ipynb
├── Multiple_Linear_Regression.ipynb
└── Ordinary_Least_Square_Method.ipynb
```
</details>

**Keywords:** Jupyter · Classification · Regression · Notebook data · Model fitting · Analysis

## Original project documentation

# Repository for YBI Foundation Internship

This repository features advanced data science projects including Hand-Written Digit Prediction, Multiple Linear Regression, and Ordinary Least Squares (OLS) Method analysis. These projects showcase analytical excellence and data-driven innovation in a professional context.

## Project Descriptions

- **Hand-Written Digit Prediction:** A Jupyter Notebook implementing a classification analysis for predicting hand-written digits.
- **Multiple Linear Regression:** A Jupyter Notebook demonstrating the application of multiple linear regression in analyzing datasets.
- **Ordinary Least Squares (OLS) Method:** A Jupyter Notebook exploring the Ordinary Least Squares method for regression analysis.

## Repository Navigation

- `Hand_Written_Digit_Prediction_Classification_Analysis.ipynb`: Notebook for hand-written digit prediction.
- `Multiple_Linear_Regression.ipynb`: Notebook for multiple linear regression analysis.
- `Ordinary_Least_Square_Method.ipynb`: Notebook for OLS method analysis.

## About

This repository is created for the YBI Foundation Internship program. It serves as a showcase of data science skills and expertise in various analytical techniques.

## Releases and Packages

- No releases or packages published yet.

## Languages

- Jupyter Notebook: 100.0%

