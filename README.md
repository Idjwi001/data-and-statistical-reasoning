# Data and Statistical Reasoning: Electric Vehicle Energy Use

**Author:** Crispin Busane

Project 2 of the Nanodegree: a complete statistical analysis of a real dataset, with descriptive statistics,
charts, one hypothesis test and a written report.

**Question:** Do electric SUVs use more electricity per 100 km than electric cars?

**Answer:** Yes. SUVs use on average about 2.5 kWh more per 100 km than cars (Welch's t-test, p < 0.001).

## Dataset

*Fuel consumption ratings – Battery-electric vehicles 2012–2026*, Natural Resources Canada,
[Open Government Portal](https://open.canada.ca/data/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64).
1,250 rows, 18 columns.

## Files

| File | What it is |
|---|---|
| `analysis.ipynb` | Notebook: data loading, descriptive statistics, 3 charts, hypothesis test, summary |
| `module_summary.pdf` | Statistical analysis report with citations |
| `my2012-2026-battery-electric-vehicles.csv` | Original dataset |
| `requirements.txt` | Python packages (made with `pip freeze > requirements.txt`) |

## How to run

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

Then run all cells from top to bottom. The CSV must stay in the same folder as the notebook.
