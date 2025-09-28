# 🏠 Dhaka Real Estate Price Analysis & Prediction

This project analyzes and predicts real estate prices in **Dhaka, Bangladesh** using machine learning. It is based on the dataset collected from [Kaggle](https://www.kaggle.com/datasets/mexwell/real-estate-bangladesh/data) and developed in a Kaggle Notebook ([public link](https://www.kaggle.com/code/asifamir07/dhaka-real-estate-price-analysis-prediction)).

The goal is to understand the factors that influence property prices and to build predictive models that estimate housing values.

---

## 📊 Project Workflow

1. **Data Loading & Exploration**

   * Imported the dataset into pandas.
   * Performed exploratory data analysis (EDA): summary statistics, missing value inspection, distributions, and correlation heatmaps.
   * Visualized trends using Matplotlib, Seaborn, and Missingno.

2. **Data Cleaning & Preprocessing**

   * Handled missing and inconsistent values.
   * Encoded categorical variables (Label Encoding).
   * Scaled numeric features using StandardScaler.

3. **Modeling**

   * Split dataset into training (80%) and testing (20%).
   * Built baseline **Linear Regression** model.
   * Trained **Random Forest Regressor** for nonlinear relationships.
   * Applied **K-Fold Cross-Validation** to evaluate model stability and reduce variance.

4. **Evaluation**

   * Evaluated models using:

     * R² Score
     * Mean Squared Error (MSE)
     * Mean Absolute Error (MAE)
   * Compared results across models to identify the best performer.

5. **Visualization & Insights**

   * Distribution plots, boxplots, and scatter plots.
   * Correlation analysis to identify strong predictors of property price.

---

## 🛠️ Tech Stack

* **Language**: Python
* **Libraries**: pandas, numpy, matplotlib, seaborn, missingno, scikit-learn
* **Environment**: Kaggle Notebook

---

## 📌 Future Improvements

* Apply **One-Hot Encoding** (instead of LabelEncoder) for categorical features.
* Perform **hyperparameter tuning** (`GridSearchCV`, `RandomizedSearchCV`).
* Add **feature importance analysis** for Random Forest.
* Save/export trained models for deployment.
* Try advanced algorithms (XGBoost, LightGBM, CatBoost).

---

## 📂 References

* Dataset: [Kaggle – Real Estate Bangladesh](https://www.kaggle.com/datasets/mexwell/real-estate-bangladesh/data)
* Notebook: [Dhaka Real Estate Price Analysis & Prediction](https://www.kaggle.com/code/asifamir07/dhaka-real-estate-price-analysis-prediction)

---
