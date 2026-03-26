# Data Science and AI Project

## Project Overview
This project applies the full data science pipeline — Load, Clean, Analyse, Visualise, and Model — to the students dataset (or your chosen dataset). The goal is to demonstrate data cleaning, exploratory analysis, visualization, and a simple predictive model.

## Files in this repository
- students_clean.csv (or your original dataset)
- my_project_clean.csv (cleaned dataset produced by the notebook/script)
- final_project.ipynb (or final_project.py) — the code implementing the pipeline
- README.md (this file)

## Steps Completed
1. Load & Explore
   - Loaded the dataset, printed shape, column names, dtypes, and first 10 rows.
   - Short description of dataset: (Write your 2–3 sentence description here.)

2. Clean the Data
   - Counted missing values.
   - Imputed numeric columns with median, categorical columns with mode/'Unknown' where appropriate.
   - Removed duplicate rows.
   - Standardised at least one text column to lowercase.
   - Saved cleaned data to `my_project_clean.csv`.

3. Analyse
   - Q1: (Your question)
     - Code: groupby / value_counts result
     - Interpretation: (1–2 sentence explanation)
   - Q2: ...
   - Q3: ...

4. Visualise
   - Chart 1: Bar chart (title and axis labels included)
   - Chart 2: Histogram (title and axis labels included)
   - Chart 3: Scatter / box / heatmap (title and axis labels included)
   - For each chart: 1–2 sentences explanation included in the notebook.

5. Machine Learning (Bonus)
   - Target: (e.g., 'math score')
   - Features: One-hot encoded features from the cleaned dataset
   - Train/test split: 80/20
   - Model: Linear Regression
   - Results: MAE = ..., R^2 = ...
   - Example predictions for two new samples included and interpreted.

## How to run
1. Clone the repository
   git clone https://github.com/yourusername/your-repo-name.git
   cd your-repo-name

2. (Optional) Create virtual environment and install dependencies:
   python -m venv venv
   source venv/bin/activate   # Linux/Mac
   venv\Scripts\activate      # Windows
   pip install -r requirements.txt

3. Open the notebook `final_project.ipynb` in Jupyter or run `final_project.py`:
   jupyter notebook final_project.ipynb

## Notes and Justifications
- Missing value strategy: numeric -> median (robust against outliers); categorical -> mode/Unknown.
- Duplicate removal: duplicates dropped to avoid skewing counts and averages.
- One-hot encoding used for categorical features before training the linear model.

## License
This project is released under the MIT License.

## Contact
For questions, contact: your.email@example.com
