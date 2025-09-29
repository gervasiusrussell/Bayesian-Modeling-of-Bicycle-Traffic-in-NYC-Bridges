# Bayesian Modeling of Bicycle Traffic in NYC Bridges

This project implements **Bayesian Poisson regression models** to analyze and predict bicycle traffic across four New York City bridges (Brooklyn, Manhattan, Williamsburg, and Queensboro) using **temperature and precipitation** as predictors. The analysis also explores model convergence, diagnostics, and comparisons using **Bayes Factors** and **DIC**.

---

## 📂 Dataset

* Source: `data.csv` (NYC East River bridge bicyclist counts in April 2016).
* Features:

  * `Day`: Day of the month (converted to numeric weekday representation).
  * `High_Temp_F`, `Low_Temp_F`: Daily high/low temperatures in Fahrenheit.
  * `Precipitation`: Daily precipitation (cleaned and converted to numeric).
  * `Brooklyn.Bridge`, `Manhattan.Bridge`, `Williamsburg.Bridge`, `Queensboro.Bridge`: Daily bicyclist counts per bridge.
  * `Total`: Sum of all bridge counts.

---

## ⚙️ Workflow

1. **Data Cleaning**

   * Removed duplicate rows based on `Day`.
   * Fixed inconsistencies in precipitation (`0.47 (S)`, `T`).
   * Converted categorical `Day` to numeric weekday format.
   * Handled missing values and applied **Winsorization** for outliers.

2. **Exploratory Data Analysis (EDA)**

   * Univariate normality tests (Shapiro-Wilk, skewness, kurtosis).
   * Outlier detection with boxplots and IQR.
   * Correlation analysis (`corrplot`).

3. **Feature Scaling**

   * Normalized key predictors (`Day`, `High_Temp_F`, `Low_Temp_F`, `Precipitation`).

4. **Bayesian Poisson Regression**

   * Implemented in **JAGS**.
   * Modeled counts for each bridge and the total as Poisson with log-linear predictors.
   * Priors: Normal(0, 0.001) for all coefficients.
   * Fitted models with 3 chains and 1000 burn-in iterations.

5. **Diagnostics**

   * Convergence checks with **trace plots**, **Geweke**, **Gelman-Rubin**, and **autocorrelation**.
   * Computed **Effective Sample Size (ESS)** and **Standard Error of Posterior Mean (SEPM)**.

6. **Model Comparisons**

   * Baseline Poisson model vs. model with temperature–precipitation interaction.
   * Evaluated using **Bayes Factors** (`brms`) and **Deviance Information Criterion (DIC)`.

7. **Posterior Predictive Checks**

   * Bayesian p-value computed by comparing predicted vs. observed totals.

---

## 📊 Key Results

* **Manhattan Bridge** showed the highest mean bicyclist traffic among the four.
* Temperature (both high and low) was strongly correlated with total bicyclist counts.
* Posterior samples converged well across chains (confirmed by diagnostics).
* Models with **interaction terms** slightly improved explanatory power (supported by Bayes Factor).
* Bayesian p-value indicated good model fit.

---

## 🛠️ Requirements

Install required packages in R:

```r
install.packages(c("tidyverse", "rjags", "e1071", "corrplot", "plotly", "coda", "Rcpp"))
install.packages("brms")  # for Bayes Factors
```

---

## ▶️ How to Run

1. Place `data.csv` in the project directory.
2. Knit the R Markdown file (`.Rmd`) to generate the report.
3. Outputs:

   * Exploratory plots
   * Correlation matrices
   * MCMC diagnostic plots
   * Posterior summaries and model comparisons

---

## 📌 Notes

* Outliers were handled via **Winsorization** to retain data consistency.
* Precipitation values like `"T"` (trace) were replaced with a small numeric (`1`).
* All predictors were normalized for model stability.
* Posterior predictive checks confirmed that the Poisson assumption fits reasonably well.

---

## ✍️ Author

Prepared by **Gervasius Russell**
Data Science Student
