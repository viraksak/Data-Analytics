# Netflix Movies & TV Shows Exploratory Data Analysis (EDA)

An exploratory data analysis project examining the global distribution, content trends, genre compositions, and duration metrics of movies and TV shows available on Netflix.

---

## Project Overview

This project conducts a comprehensive Exploratory Data Analysis (EDA) on Netflix's content library to uncover strategic patterns in streaming offerings:
- **Data Cleansing & Preprocessing:** Identified missing values across key attributes (`director`, `cast`, `country`), imputed unknown records, converted release and ingestion timestamps (`date_added`), and engineered datetime features (`year_added`, `month_added`).
- **Content Type Composition:** Evaluated the balance between Movies and TV Shows.
- **Growth Over Time:** Analyzed content acquisition trends across release years and platform addition dates.
- **Geographical & Category Insights:** Identified top content-producing nations, dominant genre classifications (`listed_in`), and country coordinate mapping with interactive visualizations.

---

## Dataset Description

The dataset consists of metadata for **8,807** titles listed on Netflix:

- **File:** `netflix_titles.csv` (3.4 MB)
- **Total Records:** 8,807 rows × 12 columns
- **Features:**
  - `show_id`: Unique identifier for each title.
  - `type`: Content category (`Movie` or `TV Show`).
  - `title`: Title of the movie or show.
  - `director`: Director(s) of the content (missing values imputed as `Unknown`).
  - `cast`: Main actors/actresses involved.
  - `country`: Country or countries where the content was produced.
  - `date_added`: Date when the title was added to Netflix.
  - `release_year`: Original release year of the title.
  - `rating`: Age and content maturity rating (e.g., TV-MA, TV-14, PG-13).
  - `duration`: Total run time in minutes (movies) or seasons (TV shows).
  - `listed_in`: Associated genres and categories.
  - `description`: Brief synopsis/summary of the title.

---

## Key Insights & Findings

1. **Content Mix:** Movies constitute the majority of titles (~70%) compared to TV Shows (~30%).
2. **Library Expansion:** Rapid acceleration of catalog additions occurred between 2016 and 2020, representing Netflix's major international expansion phase.
3. **Leading Producers:** The United States, India, the United Kingdom, Canada, and France lead production volume, with India heavily skewed towards movies and the UK producing a higher ratio of TV series.
4. **Genre Trends:** International Movies, Dramas, and Comedies represent the most frequent categories across the library.

---

## Technologies Used

- **Python 3**
- **Pandas** — Data wrangling, cleaning, missing data handling, and aggregation
- **NumPy** — Numerical operations
- **Matplotlib & Seaborn** — Statistical charting and distribution plots
- **Plotly** — Geographic spatial mapping and coordinate visualization
- **Jupyter Notebook**

---

## Project Structure

```text
05_Netflix_Movies_and_TV_Shows_EDA/
├── netflix.ipynb               # Full EDA Jupyter Notebook with preserved outputs
├── netflix_titles.csv          # Root dataset copy for direct notebook execution
├── README.md                   # Project documentation and summary
└── datasets/
    └── netflix_titles.csv      # Standardized datasets directory copy
```
