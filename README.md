# Data-Driven Exploration of Bestselling Books

Exploratory data analysis of 700 bestselling books (top 50 per year, 2009–2022), framed as an online bookstore question: what do bestsellers have in common, and how do price, rating and popularity relate?

## What's inside
- Data loading, cleaning and a column-by-column description
- Filtering and grouping questions (e.g., ratings vs. number of reviews)
- Feature engineering: `reviews_per_year`, price categories, a "blockbuster" flag
- Visual analysis: rating distribution, price by genre, reviews vs. rating (log scale), rating trends over time, correlation heatmap
- Summary of insights for publishers

## Key findings
- Bestsellers almost always have very high ratings (mean 4.64, median 4.70); 99% are rated 4.0 or higher.
- Non-fiction is pricier than fiction (median $12 vs. $9).
- The number of reviews barely correlates with rating (r = 0.08), so popularity doesn't guarantee a higher score.
- 153 books (about 22%) meet the "blockbuster" definition (rating ≥ 4.7 and ≥ 20,000 reviews).

## Tools
Python · pandas · NumPy · Matplotlib · seaborn · Google Colab

## How to run
Download the Amazon Top 50 Bestselling Books 2009–2022 dataset (Kaggle), save it as `bestsellers.csv` next to the notebook, and run `bestsellers_eda.ipynb`.

*Notebook commentary is in Hebrew. Coursework, Machine Learning course, Ben-Gurion University (2026).*
