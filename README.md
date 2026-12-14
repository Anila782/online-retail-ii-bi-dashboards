# Online Retail II: Data Preprocessing and BI Dashboards

Business Analytics project on the [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) dataset: 1,067,371 transaction lines from a UK online gift retailer, December 2009 to December 2011. The raw data is cleaned in an 18-step pipeline, modelled as a star schema, and presented as four interactive dashboards in both **Power BI** and **Tableau**.

## Headline numbers

| | |
|---|---|
| Rows after cleaning | 1,028,743 |
| Revenue | £18,854,778.33 |
| Orders | 49,337 |
| Identified customers | 5,940 |
| Average order value | £382.16 |
| Return rate | 7.2% |
| Double-counted revenue removed | £431,716.87 |

## What is in this repo

| Path | Contents |
|---|---|
| `Preprocessing_Walkthrough.ipynb` | The 18 cleaning steps, one per cell, with explanations and saved outputs |
| `scripts/` | The full pipeline, numbered in run order (download, profile, clean, validate, build dashboards) |
| `powerbi/` | DAX measures and Power Query (M) code as readable text |
| `tableau/RetailAnalytics.twbx` | The Tableau workbook with the data packaged inside; opens in Tableau Desktop or Tableau Public |
| `reports/` | Preprocessing report, storytelling script and viva scripts (PDF) |
| `screenshots/` | The dashboard pages |

## Techniques

Duplicate and cancellation handling, outlier treatment, missing customer IDs, star-schema modelling, RFM segmentation, customer lifetime value, ABC product analysis, year-over-year growth, and 35 validation checks that must pass before the dashboards are built.

## Data

The dataset and the cleaned files (over 100 MB) are not included. `scripts/01_download.py` fetches the raw data from UCI.

## Tools

Python (pandas), Power BI (DAX, Power Query), Tableau, Excel

## Team

A team project by **Anila M** and **Dhanush S R** ([@dhanushsr26](https://github.com/dhanushsr26)), M.Sc. Applied Statistics and Data Analytics, Amrita Vishwa Vidyapeetham, Coimbatore.
