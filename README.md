# Book Editions, Popularity and Reader Ratings

A Data Science project combining Goodreads data distributed
through Kaggle with Open Library catalogue information.

## Research Questions

1. Are catalogue edition counts associated with Goodreads
   rating counts?
2. Are Goodreads rating counts associated with average ratings?
3. How sensitive are the findings to low rating counts,
   extreme observations and representative-record selection?

## Data and Scope

The original Goodreads file contains 11,127 records.
Four malformed CSV records were repaired with documented changes.

Eligibility checks produced 10,449 records.
A reproducible sample of 500 records was selected for
Open Library lookup.

Following validation, 425 Goodreads records were accepted.
Work-level deduplication produced 421 distinct works.

Each work is represented by one selected Goodreads record.
Ratings are not summed across editions.

The five-book pilot checks the integration workflow.
It is separate from the main statistical analysis.

## Main Findings

| Relationship | Spearman's rho | Individual 95% BCa interval |
|---|---:|---|
| Edition count and rating count | 0.427 | 0.335–0.507 |
| Rating count and average rating | 0.144 | 0.046–0.241 |

Bonferroni-adjusted permutation p-values are 0.0004 and
0.0072, respectively.

Both associations remain positive in the examined
sensitivity scenarios. The second association remains weak.

The findings describe the matched sample and do not
establish causation.

## Methods

- CSV inspection and documented repair.
- Identifier validation and eligibility checks.
- Cached Open Library API requests.
- Title and author normalization for candidate screening.
- Documented matching decisions and work-level deduplication.
- Exploratory statistics and visualizations.
- Spearman correlations.
- Paired BCa bootstrap confidence intervals.
- Permutation tests with Bonferroni adjustment.
- Sensitivity analysis.

## Project Structure

- `books_project.ipynb`: main analysis and references.
- `requirements.txt`: versions of the analysis libraries.
- `self_assessment.md`: assessment against the course criteria.
- `data/raw/`: original data and pilot inputs.
- `data/raw/openlibrary_batches/`: cached main API responses.
- `data/manual/`: documented matching decisions.
- `data/processed/`: generated datasets and processing logs.
- `reports/tables/`: results and environment information.
- `reports/figures/`: exported figures.

## Reproducing the Analysis

Use the Python version recorded in
`reports/tables/environment_versions.json`.

From an activated Python environment, open a terminal in
the project root and install the dependencies:

```bash
python -m pip install -r requirements.txt jupyterlab ipykernel
```

Start JupyterLab:

```bash
python -m jupyterlab
```

Open `books_project.ipynb`, select the intended Python kernel
and run all cells from a restarted kernel.

Keep `RUN_LIVE_REQUESTS = False`.

The main analysis uses 20 cached Open Library batches.
Original input files, cached responses and the completed
matching-decision file must be present.

A successful run produces 421 distinct works, the statistical
result tables and four figures.

Dependency installation may require internet access.
The analysis uses the supplied inputs without new API requests.

## Limitations

- Records were sampled at edition level before deduplication.
- Matching exclusions may affect sample composition.
- Goodreads measures describe selected representative records.
- Rating count is a proxy for popularity.
- Edition count reflects Open Library catalogue coverage.
- The sources may represent different observation periods.
- Author and series dependence is not modelled.
- The analyses are exploratory and do not establish causation.

## Sources and Assistance

- [Goodreads-books on Kaggle](https://www.kaggle.com/datasets/jealousleopard/goodreadsbooks)
- [Open Library](https://openlibrary.org/)
- [Open Library Search API](https://openlibrary.org/dev/docs/api/search)

Full references, course resources and AI-assistance disclosures
are included in the notebook.

Matching decisions and supporting evidence are retained in
`data/manual/openlibrary_match_decisions.csv`.