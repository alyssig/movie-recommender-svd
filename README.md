# Movie Ratings & Recommendation Foundations

**An exploratory Python notebook studying sparse user–movie ratings.**

This project prepares the data foundation for an SVD-based recommendation experiment. The current notebook explores ratings matrices and missing data; it does not yet implement a trained recommender.

## What is implemented

- A six-user, six-movie example with missing ratings represented by `NaN`.
- Download and loading of the GroupLens MovieLens 100K dataset.
- Rating-distribution visualization and descriptive statistics.
- Construction of a user-by-movie ratings matrix.
- Analysis of rating sparsity, user activity, and frequently rated movies.
- Written discussion of hidden preferences and low-rank modeling.

The notebook's saved output reports 100,000 ratings from 943 users across 1,682 movies, with approximately 93.7% of matrix entries missing. These are saved notebook results, not a new execution or model-quality benchmark.

## Explore the notebook

[01 — Ratings matrix](notebooks/01_ratings_matrix.ipynb)

## Run locally

Use Python with Jupyter Notebook or JupyterLab. In your preferred virtual environment:

```sh
python -m pip install numpy pandas matplotlib jupyterlab
python -m jupyterlab
```

Open `notebooks/01_ratings_matrix.ipynb` and run its cells in order.

The notebook downloads MovieLens 100K from GroupLens on first run, so an internet connection is required. No pinned environment or automated test suite is currently provided.

## Repository structure

- `notebooks/01_ratings_matrix.ipynb` — exploratory analysis and exercises.
- `src/` — placeholder for future reusable code.
- `figures/` — placeholder for future exported figures.
- `LICENSE` — repository license; third-party data has separate terms.

## Planned work

Prepare missing-data handling, implement an appropriate recommendation baseline and low-rank model, and evaluate predictions on held-out ratings. Recommendation accuracy has not been established.

## Data

[MovieLens 100K, GroupLens](https://grouplens.org/datasets/movielens/100k/). Review its usage terms before reusing or redistributing the dataset.

[Alyssia (Gabrielle) Gaston](https://alyssia-gaston.netlify.app/) · University of South Carolina
