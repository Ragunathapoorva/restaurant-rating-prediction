# Restaurant Rating Prediction Using Machine Learning
End-to-End Supervised Machine Learning Project
Python · Pandas · NumPy · Scikit-learn · Random Forest Regression 

---

## Overview

Restaurant Rating Prediction is a supervised machine learning project designed to predict restaurant ratings using structured restaurant data.

The project focuses on transforming raw restaurant information into meaningful numerical features, training a Random Forest Regression model, and evaluating its predictive performance.

It demonstrates a complete machine learning workflow, including data cleaning, preprocessing, feature encoding, model development, evaluation, and feature importance analysis.

## Project Objectives

- Analyze structured restaurant datasets.
- Perform data cleaning and preprocessing.
- Handle missing and inconsistent values.
- Convert categorical variables into machine-readable features.
- Develop a Random Forest Regression model.
- Evaluate model performance using regression metrics.
- Identify important features influencing predictions.

## Technology Stack

| Technology              | Application               |
| ----------------------- | ------------------------- |
| Python                  | Core programming          |
| Pandas                  | Data manipulation         |
| NumPy                   | Numerical computation     |
| Scikit-learn            | ML model development      |
| Random Forest Regressor | Rating prediction         |
| Jupyter Notebook        | Data exploration          |
| Matplotlib              | Data visualization        |
| Seaborn                 | Statistical visualization |

## Repository Structure

```text
restaurant-rating-prediction/
│
├── dataset/
├── notebooks/
│   └── restaurant_analysis.ipynb
├── src/
│   ├── __init__.py
│   ├── data_preprocessing.py
│   ├── train.py
│   └── evaluate.py
├── models/
├── reports/
├── screenshots/
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Machine Learning Workflow

### 1. Data Collection

Load restaurant information from a structured CSV dataset.

### 2. Data Preprocessing

- Remove irrelevant and high-cardinality columns where appropriate.
- Clean restaurant rating values.
- Convert approximate restaurant costs into numerical values.
- Handle missing numerical and categorical values.
- Prepare data for machine learning.

### 3. Feature Engineering

Transform categorical variables into numerical representations and prepare input features for model training.

### 4. Model Development

Train a Random Forest Regressor using Scikit-learn.

The model learns relationships between restaurant attributes and their corresponding ratings.

### 5. Model Evaluation

Evaluate the model using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### 6. Feature Importance

Analyze feature importance to understand which restaurant attributes contribute most to model predictions.

## Model Configuration

| Parameter            | Configuration           |
| -------------------- | ----------------------- |
| Algorithm            | Random Forest Regressor |
| Number of estimators | 100                     |
| Test size            | 20%                     |
| Random state         | 42                      |
| Learning type        | Supervised Learning     |
| Problem type         | Regression              |
| Target variable      | Restaurant Rating       |

## Installation and Execution

### Prerequisites

- Python 3.10 or above
- pip
- Git
- Jupyter Notebook (optional)

### Step 1: Clone the repository

```bash
git clone https://github.com/Ragunathapoorva/restaurant-rating-prediction.git
```

### Step 2: Navigate to the project directory

```bash
cd restaurant-rating-prediction
```

### Step 3: Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Add the dataset

Place your CSV dataset inside the `dataset/` directory.

### Step 6: Run the notebook

```bash
jupyter notebook
```

Open:

`notebooks/restaurant_analysis.ipynb`

Execute the cells sequentially.

## Model Evaluation

The trained model is evaluated using regression metrics.

| Metric   | Purpose                                   |
| -------- | ----------------------------------------- |
| MSE      | Measures squared prediction error         |
| RMSE     | Measures prediction error in rating units |
| R² Score | Measures explained variance               |

Actual evaluation results will be added after model execution.

## Key Learning Outcomes

- Practical experience with Python for data science.
- Data cleaning and preprocessing techniques.
- Handling missing values.
- Categorical feature transformation.
- Supervised machine learning.
- Regression model development.
- Model evaluation and interpretation.
- Feature importance analysis.

## Future Enhancements

- Compare Random Forest with XGBoost and Gradient Boosting.
- Implement cross-validation and hyperparameter tuning.
- Add exploratory data analysis dashboards.
- Build an interactive Streamlit application.
- Develop a FastAPI prediction service.
- Deploy the application for real-world demonstration.

## Limitations

- Predictions depend on the quality and representativeness of the dataset.
- Historical restaurant ratings may not represent current customer opinions.
- Model performance must be validated on unseen data.
- Predicted ratings should be treated as estimates, not guaranteed outcomes.

## Author

**Ragunath S**

Information Technology Graduate | Aspiring Machine Learning Engineer | Full Stack Developer

- GitHub: [Ragunathapoorva](https://github.com/Ragunathapoorva)
- LinkedIn: [Ragunath S](https://www.linkedin.com/in/ragunath-suresh-8b586b268/)
- Portfolio: [Personal Portfolio](https://ragunathapoorva.github.io/Ragunath-portfolio/)

---

If you find this project useful, consider giving the repository a ⭐ star.

**Built with Python and Machine Learning.**


