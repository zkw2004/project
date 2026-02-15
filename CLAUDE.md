# CLAUDE.md

## Project Overview

NBA Stats is a Python-based data science project that scrapes 2024 NBA playoff statistics from basketball.realgm.com and performs exploratory data analysis. The project uses a single Jupyter notebook to answer questions about player performance, team statistics, and correlations between physical attributes and game metrics.

## Repository Structure

```
project/
├── CLAUDE.md                  # AI assistant guide (this file)
├── README.md                  # Project description and video demo link
└── nba_stats (1).ipynb        # Main Jupyter notebook (all analysis code)
```

This is a single-notebook project with no package structure, build system, or test suite.

## Tech Stack

- **Language:** Python 3
- **Environment:** Jupyter Notebook
- **Key Libraries:**
  - `pandas` — DataFrames and data manipulation
  - `numpy` — Numerical computation (correlation coefficients)
  - `matplotlib` — Visualization (scatter plots, bar charts)
  - `BeautifulSoup` (bs4) — HTML parsing for web scraping
  - `requests` — HTTP requests

There is no `requirements.txt` or environment specification file. The dependencies above must be installed manually.

## Notebook Structure

The notebook (`nba_stats (1).ipynb`) contains 28 cells organized as follows:

1. **Cells 0-3:** Data acquisition — scrapes playoff stats (3 pages) and player roster data, creates two DataFrames (`df` for stats, `df1` for roster info)
2. **Cells 4-7:** Data cleaning — converts numeric columns from object to float, merges stats and roster DataFrames into `combined_df`
3. **Cells 8-9:** Question 1 — International players among top 10 scorers
4. **Cells 10-11:** Question 2 — Players with 100% free throw percentage
5. **Cells 12-15:** Question 3 — Age vs. minutes played correlation (result: 0.195, weak)
6. **Cells 16-22:** Question 4 — Height vs. blocks per game correlation (overall: 0.367 weak; top 20 players: 0.545 moderate)
7. **Cells 23-24:** Question 5 — Turnover records of top 10 players (bar chart)
8. **Cells 25-26:** Question 6 — Team average points per game (bar chart)

## Key DataFrames

| Variable | Source | Description |
|----------|--------|-------------|
| `df` | Playoff stats pages | 213 players, 23 columns (GP, MPG, PPG, FG%, etc.) |
| `df1` | Player roster page | Player info (position, height, weight, age, nationality, draft status) |
| `combined_df` | Merge of df + df1 | Full dataset used for analysis |

## Data Sources

- **Playoff stats:** `https://basketball.realgm.com/nba/playoffs/team/NBA/0/stats/2024/Averages/All/points/All/desc/{page}/Playoffs`
- **Player roster:** `https://basketball.realgm.com/nba/players`

Note: The scraped data is from the 2024 NBA Playoffs. Results depend on the website remaining available and structurally unchanged.

## Coding Conventions

- **Variable naming:** Short, lowercase names (e.g., `df`, `df1`, `combined_df`, `num_data`)
- **No functions except:** `convert_to_cm()` for height conversion and `top_player()` for computing weighted stats
- **Inline analysis:** Each question is answered in 1-2 code cells preceded by a markdown cell stating the question
- **No error handling:** Web requests and parsing have no try/except blocks
- **No spacing in expressions:** Code uses compact style (e.g., `df[num_data]=df[num_data].astype('float')`)

## Development Workflow

1. Open the notebook in Jupyter (or JupyterLab, VS Code, Google Colab)
2. Run all cells sequentially — cells depend on prior cell outputs
3. Web scraping cells require internet access to basketball.realgm.com

### Running the notebook from CLI

```bash
jupyter nbconvert --to notebook --execute "nba_stats (1).ipynb" --output executed_notebook.ipynb
```

Or interactively:

```bash
jupyter notebook "nba_stats (1).ipynb"
```

## Common Pitfalls

- **Filename has spaces and parentheses:** Always quote the filename — `"nba_stats (1).ipynb"`
- **All columns start as object type:** Numeric columns must be cast to float before mathematical operations (done in cell 6)
- **Sequential cell dependency:** Cells must be run in order; the merged `combined_df` is required by all analysis cells
- **No dependency pinning:** Library version changes could break the scraping or analysis
- **Web scraping fragility:** If the website structure changes, BeautifulSoup selectors will fail silently or error

## No Build/Test/Lint Commands

This project has no:
- Build system or package manager configuration
- Test suite or test runner
- Linting or formatting configuration
- CI/CD pipeline
- Pre-commit hooks
