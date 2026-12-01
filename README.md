# Heart Disease Prediction

## About the Project

This is a beginner-level machine learning project. The goal is to use a heart disease dataset to build a model that predicts whether a person may have heart disease or not.

This project helped me understand the basic steps of a supervised machine learning workflow.

## Technologies Used

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Load the heart disease dataset.
2. Explore the data and understand its columns.
3. Check and handle missing values.
4. Remove duplicate rows and outliers.
5. Perform data visualization and exploratory data analysis (EDA).
6. Encode categorical features.
7. Select important features.
8. Split the data into training and testing sets.
9. Scale the features.
10. Train and compare different machine learning models.
11. Evaluate the model performance.

## Machine Learning Models

The notebook compares these classification models:

- Logistic Regression
- Decision Tree
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Random Forest

Logistic Regression is also evaluated separately using accuracy, F1-score, a classification report, ROC curve, ROC-AUC score, and 5-fold cross-validation.

## Dataset

The notebook uses a file named `heart.csv`.

Make sure you have the dataset before running the notebook. Place `heart.csv` in the same folder as the notebook, or update the file path in the data-loading cell.

```python
df = pd.read_csv("heart.csv")
```

The target column is `target`:

- `0` = No heart disease
- `1` = Heart disease present

## How to Run

1. Clone or download this repository.
2. Install Python if it is not already installed.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Make sure `heart.csv` is available in the correct location.
5. Open the notebook:

   ```bash
   jupyter notebook
   ```

6. Open `ds_poject(1).ipynb` and run the cells from top to bottom.

You can also upload the notebook and dataset to Google Colab and run it there. If you use Google Colab, make sure the dataset path in the notebook is correct.

## Note

This project is for learning and educational purposes only. It is not a medical diagnosis tool and should not be used to make healthcare decisions.

## Author

**Aftab Aalam**
