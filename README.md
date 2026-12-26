# Global Temperature Analysis and Forecasting

## Project Overview

This project explores global temperature records from 1900 to 2023. It looks at how surface temperature changes over time and studies how temperature is related to other climate variables, including carbon dioxide.

The work includes data inspection, cleaning, visual analysis, statistical tests and forecasting. It also compares a few models to see how well they estimate temperature values.

## Dataset

The notebook expects a CSV file named:

`global_temperature_unclean.csv`

The file used in the notebook contains 38,092 rows and 36 columns before cleaning.

The dataset is not included in this repository. Add it only if you have permission to share it. If it cannot be shared, obtain it from the source or access location provided by your course instructor and place it in the project folder before running the notebook.

**Dataset source:** Add the original dataset URL or its full source/citation here before submitting. The notebook itself does not identify the original download source, so this information needs to be confirmed from the dataset provider or course materials.

## Repository Structure

```text
project-repository/
├── README.md
├── requirements.txt
├── data/
│   └── (place the permitted dataset here, if sharing is allowed)
├── notebooks/
│   └── tools_and_techniques_project.ipynb
├── src/
│   └── (reusable Python files, if added)
└── figures/
    └── (selected charts for the report or presentation)
```

The current project is organised around one main notebook. The `src/` folder is optional unless reusable code is moved out of the notebook. The charts are created in a folder named `charts` when the notebook runs; copy the final figures you want to share into `figures/` and update the folder name in the notebook if you want it to save them there directly.

## Environment Setup

Use Python 3.10 or later.

1. Download or clone this repository.
2. Make sure the dataset file is available in the project folder, or update the file path in the notebook.
3. (Recommended) Create and activate a virtual environment.
4. Install the required packages:

```bash
pip install -r requirements.txt
```

## How to Run

### Google Colab

1. Open `notebooks/tools_and_techniques_project.ipynb` in Google Colab.
2. Upload `global_temperature_unclean.csv` when the notebook asks for it, or place it where the notebook can access it.
3. Run the notebook from the first cell to the last cell.

### Jupyter Notebook or VS Code

1. Open the project folder in VS Code, or start Jupyter from that folder.
2. Install the packages listed in `requirements.txt`.
3. Place `global_temperature_unclean.csv` in the project folder (the same folder from which the notebook is run), or change the `FILE` path in the data-loading cell.
4. Open the notebook and run all cells from top to bottom.

The notebook creates a `charts/` folder for saved plots and exports a cleaned file named `global_temperature_clean.csv`. These are generated outputs, not required input files.

## Workflow

1. **Load and inspect:** Read the raw CSV and check its size, columns and data quality.
2. **Clean the data:** Remove duplicate records and invalid temperature rows, remove unused columns, handle missing values and create date-related columns.
3. **Explore the data:** Examine temperature patterns by year, month, decade and latitude band. Visualisations include heatmaps, maps, boxplots and correlation plots.
4. **Statistical analysis:** Calculate summary statistics, correlations and hypothesis tests to examine differences between groups and climate variables.
5. **Train and compare models:** Compare a baseline with Linear Regression and ARIMA for yearly temperature data. The notebook also evaluates Multiple Linear Regression and Random Forest using climate features.
6. **Forecast:** Produce forecasts for the years 2024 to 2043 and display uncertainty intervals for the yearly trend and ARIMA forecasts.

Run the notebook in order because later sections use dataframes, functions and model results created in earlier cells.

## Outputs

When the notebook completes, it can create:

- A cleaned dataset: `global_temperature_clean.csv`
- Static charts in the `charts/` folder
- An interactive map HTML file
- A ZIP archive of the charts in Google Colab

The notebook prints model evaluation metrics and a final summary. Use the values produced by a fresh run of the notebook in your report; do not copy results from an old run if the dataset or code has changed.

## Notes

- The original dataset is required to reproduce the analysis.
- Do not upload data unless its licence and sharing conditions allow public redistribution.
- Do not commit private information, access tokens, API keys or machine-specific file paths.
- The current notebook is a combined workflow rather than four separate notebooks. It should be run from top to bottom.
