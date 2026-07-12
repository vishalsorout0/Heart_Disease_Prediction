# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Project Overview

This project aims to predict whether a person is likely to have heart disease based on various medical attributes such as age, blood pressure, cholesterol level, heart rate, chest pain type, and exercise-induced angina.

The project follows a complete machine learning pipeline including data exploration, data cleaning, preprocessing, feature engineering, model training, and evaluation. Multiple classification algorithms were compared, and Logistic Regression achieved the best performance on the test dataset.

---

## 🎯 Objectives

* Perform Exploratory Data Analysis (EDA) on heart disease data.
* Clean and preprocess medical features.
* Encode categorical variables and scale numerical features.
* Train multiple machine learning classification models.
* Compare model performance using evaluation metrics.
* Select the best-performing model for heart disease prediction.

---

## 📂 Dataset Information

The dataset contains patient health records with features related to cardiovascular conditions.

### Features

* Age
* Sex
* ChestPainType
* RestingBP
* Cholesterol
* FastingBS
* RestingECG
* MaxHR
* ExerciseAngina
* Oldpeak
* ST_Slope

### Target Variable

* **HeartDisease**

  * `0` → No Heart Disease
  * `1` → Heart Disease

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

* Dataset shape and information analysis
* Descriptive statistics
* Duplicate value detection
* Target class distribution visualization
* Histograms and KDE plots for numerical features
* Count plots for categorical features
* Box plots and violin plots
* Correlation heatmap

---

## 🧹 Data Cleaning

### Cholesterol

Several records contained a cholesterol value of `0`, which is medically unrealistic.

Since the feature was highly skewed, zero values were replaced using the median of non-zero cholesterol values.

### Resting Blood Pressure

Some observations contained a resting blood pressure value of `0`, which is also medically unrealistic.

Since the distribution was approximately normal after removing zeros, missing values were replaced using the mean.

---

## ⚙️ Data Preprocessing

### Categorical Encoding

Categorical variables were converted into numerical form using one-hot encoding.

```python
pd.get_dummies(df, drop_first=True)
```

### Feature Scaling

The following numerical features were standardized using StandardScaler:

* Age
* RestingBP
* Cholesterol
* MaxHR
* Oldpeak

---

## 🤖 Machine Learning Models

The following classification algorithms were trained and evaluated:

1. Logistic Regression
2. Random Forest Classifier
3. Support Vector Machine (SVM)
4. XGBoost Classifier

---

## 📈 Model Evaluation Metrics

The models were compared using:

* Accuracy Score
* F1 Score
* Classification Report

  * Precision
  * Recall
  * F1-Score

---

## 🏆 Results

| Model               | Accuracy | F1 Score |
| ------------------- | -------: | -------: |
| Logistic Regression |   85.87% |   0.8738 |
| XGBoost             |   85.33% |   0.8696 |
| Random Forest       |   84.78% |   0.8667 |
| SVM                 |   83.70% |   0.8585 |

### Logistic Regression Classification Report

| Metric    | Class 0 | Class 1 |
| --------- | ------: | ------: |
| Precision |    0.80 |    0.91 |
| Recall    |    0.88 |    0.84 |
| F1 Score  |    0.84 |    0.87 |

Overall Accuracy: **85.87%**

---

## ✅ Conclusion

Among all the evaluated models, **Logistic Regression** delivered the highest Accuracy and F1 Score. The model achieved strong predictive performance while remaining computationally efficient and easily interpretable, making it a suitable choice for heart disease prediction.

This project demonstrates the complete machine learning workflow for solving a real-world healthcare classification problem and highlights the importance of data preprocessing and model evaluation in building reliable predictive systems.

