# Heart Dataset Analysis

This project explores and visualizes a heart-related dataset (`heart.csv`) using Python and Jupyter Notebook.  
The notebook covers data loading, cleaning, basic statistics, and several customized visualizations.

---

## 📂 Project Structure
heart.ipynb # Jupyter notebook with all analysis and plots
heart.csv # Dataset (if included)
README.md # This file

---

## 🧮 Analysis Steps
1. **Data Loading & Cleaning**  
   * Load CSV with pandas  
   * Inspect columns, data types, and handle any missing values

2. **Basic Statistics**  
   * Descriptive statistics of numerical features  
   * Grouping by `DEATH_EVENT` to compare patient groups

3. **Visualizations** (matplotlib)
   * Line chart: Cholesterol trend by patient index  
   * Bar chart: Average MaxHR by death event  
   * Histogram: Age distribution  
   * Scatter plot: Age vs. Serum Creatinine with death-event color map

---

## 🛠️ Requirements
* Python 3.x  
* Jupyter Notebook  
* pandas  
* matplotlib  
* numpy

Install dependencies:
```bash
pip install pandas matplotlib numpy
