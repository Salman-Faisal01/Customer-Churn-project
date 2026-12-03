# Customer Churn Prediction

A supervised machine learning project that predicts whether a customer is likely to leave (churn) a service, based on their account and usage details.

## Project Overview

Customer churn is when customers stop using a company's service. This project analyzes customer data and trains a classification model to identify customers at risk of leaving, so a business can take action to keep them.

## Dataset

- **File:** `Customer-Churn.csv`
- **Source:** [add the Kaggle or other download link here]
- **Target column:** `Churn` (Yes/No)

> The dataset is not included in this repository. Download it from the link above and place it in the same folder as the notebook.

## Workflow

1. Load and explore the data
2. Clean the data (handle missing values, fix data types)
3. Encode categorical features and scale numeric ones
4. Split into training and test sets
5. Train models: [e.g. Logistic Regression, Random Forest]
6. Evaluate with accuracy, precision, recall, F1-score and a confusion matrix

## Results

- Best model: [model name]
- Accuracy: [XX%]
- Notes: [one or two lines about what you found, e.g. which features affect churn most]

## Technologies Used

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Salman-Faisal01/Customer-Churn-project.git
   cd Customer-Churn-project
   ```
2. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Download `Customer-Churn.csv` and place it in the project folder.
4. Open the notebook:
   ```bash
   jupyter notebook customer_leaving_pr.ipynb
   ```

## Author

**Salman Faisal**
GitHub: [Salman-Faisal01](https://github.com/Salman-Faisal01)
