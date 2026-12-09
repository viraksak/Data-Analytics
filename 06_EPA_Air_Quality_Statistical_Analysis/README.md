# EPA Air Quality Statistical Analysis (Course 4: The Power of Statistics)

A statistical analysis project using U.S. Environmental Protection Agency (EPA) Air Quality Index (AQI) data to compute descriptive statistics, model probability distributions, evaluate the empirical rule, and detect outliers using z-scores.

---

## Project Overview

Developed as part of **Google Advanced Data Analytics — Course 4: The Power of Statistics**, this project covers two core statistical analysis labs on U.S. carbon monoxide (CO) Air Quality Index (AQI) measurements:

1. **Descriptive Statistics (`Activity_Explore descriptive statistics.ipynb`):**
   - Summarizes central tendency (mean, median) and dispersion (standard deviation, range, min/max) of AQI readings across U.S. states.
   - Evaluates regional air quality differences and interprets summary metrics for environmental stakeholders.
2. **Probability Distributions & Outlier Detection (`Activity_Explore probability distributions.ipynb`):**
   - Examines the distribution of log-transformed AQI (`aqi_log`) via histograms and normal distribution modeling.
   - Applies the **Empirical Rule (68–95–99.7 rule)** to verify approximate normality.
   - Computes **z-scores** to identify statistical outliers (|z| > 3) and investigate extreme AQI readings.

---

## Notebooks Included

| Notebook | Description |
| :--- | :--- |
| `Activity_Explore descriptive statistics.ipynb` | Completed hands-on lab exploring descriptive statistics on EPA AQI data (with preserved outputs). |
| `Exemplar_Explore descriptive statistics.ipynb` | Official reference exemplar for the descriptive statistics lab. |
| `Activity_Explore probability distributions.ipynb` | Completed hands-on lab modeling normal distributions, empirical rule checks, and z-score outlier detection (with preserved outputs). |
| `Exemplar_Explore probability distributions.ipynb` | Official reference exemplar for the probability distributions lab. |

---

## Datasets

* **`c4_epa_air_quality.csv`** (260 rows × 10 columns): U.S. EPA carbon monoxide AQI measurements by state, county, city, and monitoring site.
* **`modified_c4_epa_air_quality.csv`** (260 rows × 8 columns): Cleaned EPA AQI dataset with log-transformed `aqi_log` column for probability distribution modeling.

---

## Technologies Used

* **Python 3**
* **Pandas & NumPy** — Data loading, summary statistics, and numerical transformations
* **SciPy (`scipy.stats`)** — Normal distribution modeling and z-score calculations
* **Matplotlib & Seaborn** — Histograms and distribution plots
* **Jupyter Notebook**

---

## Folder Structure

```text
06_EPA_Air_Quality_Statistical_Analysis/
├── Activity_Explore descriptive statistics.ipynb
├── Exemplar_Explore descriptive statistics.ipynb
├── Activity_Explore probability distributions.ipynb
├── Exemplar_Explore probability distributions.ipynb
├── c4_epa_air_quality.csv
├── modified_c4_epa_air_quality.csv
├── README.md
└── datasets/
    ├── c4_epa_air_quality.csv
    └── modified_c4_epa_air_quality.csv
```
