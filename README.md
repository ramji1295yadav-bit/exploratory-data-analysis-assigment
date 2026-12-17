# exploratory-data-analysis-assigment
# Exploratory Data Analysis Assignment

## Overview

This project performs exploratory data analysis (EDA) on a dataset using Python and Jupyter Notebook. It includes data exploration and visualizations to understand categorical variables.

The attached notebook contains a count plot showing the distribution of vehicle transmission types in the `Transmission Type` column.

## Files

- `Exploratory_Data_Analysis_Assignment.ipynb` - Jupyter Notebook with the analysis.
- Dataset file - Add the dataset used by the notebook to the project folder.

## Requirements

- Python 3
- Jupyter Notebook
- pandas
- matplotlib
- seaborn

Install the required packages:

```bash
pip install jupyter pandas matplotlib seaborn
```

## How to Run

1. Download or clone this project.
2. Place the dataset in the project folder.
3. Open a terminal in the project folder.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Exploratory_Data_Analysis_Assignment.ipynb`.
6. Update the dataset-loading code with your dataset file name, if needed.
7. Run all notebook cells in order.

## Analysis

The notebook creates a horizontal count plot for the `Transmission Type` column:

- **Y-axis:** Transmission type
- **X-axis:** Number of records
- **Purpose:** Compare the frequency of each transmission type

The dataframe must contain a column named `Transmission Type`.

## Libraries Used

- **pandas:** Load and prepare data
- **matplotlib:** Create plots
- **seaborn:** Create statistical visualizations
- **Jupyter Notebook:** Run and document the analysis
