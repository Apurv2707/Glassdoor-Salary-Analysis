# Glassdoor Salary Analysis (Tech & Data Jobs)

Which job roles, locations and company types pay the most? An exploratory analysis of Glassdoor job postings.

## Problem
Job seekers and employers need to know how pay varies by role, location, company size and sector. This project cleans raw Glassdoor postings and compares salaries across these groups.

## Dataset
- Glassdoor job postings, 2017–2018. Source: [add dataset link]
- 956 rows × 15 columns raw → **718 rows** after cleaning

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn

## What I Did
1. **Cleaned the data:** removed duplicates and missing values, dropped the index column, removed the rating text from company names, replaced `-1` placeholders.
2. **Created new features:** parsed the salary range text (e.g. "$80K-$120K") with a regex into `min_salary`, `max_salary` and `avg_salary`; grouped job titles into 8 categories (Data Scientist, Data Analyst, ML Engineer, etc.); split location into city and state.
3. **Visualized the results:** salary by job title, location, company, ownership type, company size and job category, plus job counts by sector, a correlation heatmap and a box plot.

## Key Insights
- **ML Engineer (~$134K) and Data Scientist (~$118K)** have the highest average salaries.
- **Data Analyst roles average ~$67K**, roughly 43% below Data Scientist roles.
- [Add one insight about location, e.g. which state or city pays most, after printing `top_locations`]
- [Add one insight about company size or sector]

## Limitations
- Data is from 2017–2018, so current salaries will differ.
- Salaries are Glassdoor estimates, not actual pay.
- Only postings with a parseable salary range were kept.

## Project Structure
```
notebooks/glassdoor_salary_analysis.ipynb
data/            (dataset link in this README)
requirements.txt
```

## How to Run
```
pip install -r requirements.txt
jupyter notebook notebooks/glassdoor_salary_analysis.ipynb
```
Place the dataset CSV in the same folder the notebook reads from.

