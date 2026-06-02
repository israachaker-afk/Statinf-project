# Survival Analysis of Startups using Statistical Models

## Overview

This project focuses on analyzing the **survival time of startups** using statistical methods.

The goal is to model how long startups survive before failure or exit, and to identify the most appropriate statistical distribution and estimation techniques.

The study evolves from classical survival models to more advanced approaches, including **Maximum Likelihood Estimation improvements** and **Accelerated Failure Time (AFT) models** with covariates.

---

## Objectives

- Study startup survival time using statistical modeling  
- Compare different survival distributions  
- Select the best-fitting model based on statistical criteria  
- Improve parameter estimation using advanced likelihood-based methods  
- Enhance the model using an Accelerated Failure Time (AFT) framework  
- Introduce features to improve realism of predicted survival times  

---

## Methodology

1. Data collection of startup lifetimes  
2. Exploratory statistical analysis  
3. Fitting survival models (candidate distributions)  
4. Parameter estimation using classical methods  
5. Improvement using Maximum Likelihood Estimation refinements  
6. Model enhancement using Accelerated Failure Time (AFT) model  
7. Feature integration to improve prediction realism  

---

## Key Improvements

- Identified a better parameter estimation method based on likelihood optimization  
- Transitioned from basic survival models to AFT modeling  
- Added explanatory variables to improve predictions  
- Corrected unrealistic mean survival time estimates  
- Improved model interpretability and realism  

---

## Technologies Used

- Python  
- NumPy / Pandas  
- SciPy / Statsmodels  
- Survival Analysis methods  
- Mathematical statistics  
- Jupyter Notebook  

---

## Key Concepts

- Survival Analysis  
- Probability distributions  
- Maximum Likelihood Estimation (MLE)  
- Accelerated Failure Time (AFT) models  
- Statistical inference  
- Feature-based modeling  

---

## Project Structure

```bash id="statproj2"
startup-survival-analysis/
│
├── data/              # Startup survival dataset
├── notebooks/        # Statistical analysis and modeling
├── models/           # Fitted models and estimation methods
├── figures/          # Plots and survival curves
├── utils/            # Helper functions
├── README.md
