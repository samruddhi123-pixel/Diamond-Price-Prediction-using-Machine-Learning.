# 💎 Diamond Price Prediction using Machine Learning

A beginner-friendly machine learning project that predicts diamond prices using **Python** and **Linear Regression** in Jupyter Notebook.

## Project overview

The notebook uses these input features:
- `carat`
- `cut`
- `color`
- `clarity`

The target variable is:
- `price`

## Tools and libraries

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## Project workflow

1. Import Python libraries.
2. Load the diamond dataset.
3. Encode categorical columns (`cut`, `color`, and `clarity`) using `LabelEncoder`.
4. Select features and target.
5. Split data into training and testing sets.
6. Train a Linear Regression model.
7. Evaluate using R² score and RMSE.
8. Visualize predictions and residuals.

## Repository structure

```text
diamond-price-prediction/
├── Diamond_Price_Prediction.ipynb
├── data/
│   ├── diamonds.csv
│   └── README.md
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset setup

The original notebook expects a CSV file named `diamonds.csv`. The dataset was not included with the uploaded notebook, so add your own copy to the `data/` folder before running it.

The CSV must contain at least these columns:
`carat`, `cut`, `color`, `clarity`, and `price`.

Please check the dataset's source and license/usage terms before redistributing it publicly. If you cannot redistribute it, include the source and download instructions in `data/README.md` instead of uploading the CSV.

## Run locally

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```bash
   .venv\Scripts\activate
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Put `diamonds.csv` in `data/`.
6. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

7. Open `Diamond_Price_Prediction.ipynb` and run the cells from top to bottom.

## Evaluation

The notebook reports:
- **R² score** — how well the model explains variation in the target.
- **RMSE** — typical prediction error magnitude, in the same units as the price column.

Actual scores depend on the dataset and train/test split.

## Limitations and future improvements

- Label encoding gives categories integer codes; this can imply an artificial order to categories. Compare with One-Hot Encoding or an appropriate categorical encoding.
- Try more models such as Random Forest Regressor and Gradient Boosting.
- Add cross-validation and feature analysis.
- Test the model on a held-out dataset.

## Author

Add your name and GitHub profile link here.
