# Fantasy Premier League Player Analysis

A Jupyter notebook that gathers Fantasy Premier League data and ranks players using per-match statistics and an expected-points estimate.

## What it does

- Retrieves player, team, position, and fixture data from the Fantasy Premier League API.
- Adds player match histories to count games meeting defensive-contribution thresholds (more than 10 for defenders and more than 12 for midfielders and forwards).
- Calculates per-team-match rates for minutes, expected goals (xG), expected assists (xA), expected goals conceded (xGC), clean sheets, saves, and defensive contributions.
- Estimates points per match and prints ranked player lists, including position-specific rankings and example comparisons.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- `requests` and `pandas`; the notebook also imports `numpy`
- Internet access to reach the Fantasy Premier League API

Install the Python packages with:

```bash
python -m pip install requests pandas numpy jupyter
```

## Run

Open `fpl_analysis.ipynb` in Jupyter and run the cells from top to bottom. The notebook fetches current API data, so results depend on the latest available gameweek and API responses. The player-history loop makes one request per active player and includes a short delay between requests.

## Output

The notebook displays player tables in the notebook. A CSV export line is included but commented out; uncomment it if you want to save the combined player statistics to a CSV file.

## Notes

The expected-points calculation is a personal estimate based on the scoring logic in the notebook, not an official FPL projection. Review the thresholds and scoring assumptions before using the rankings.

