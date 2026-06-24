# 🥛 Milk Quality Prediction using Machine Learning

This project predicts the quality of milk (Good or Bad) based on its physicochemical properties using machine learning models.
Two models are compared: **Random Forest** and **Support Vector Machine (SVM)**.

---

## 📌 Project Overview

Milk quality is determined by factors such as pH, fat, protein, temperature, and other chemical properties.
This project builds a classification system that automatically predicts whether milk is of good or bad quality.

We:
- Perform Exploratory Data Analysis (EDA)
- Visualize feature relationships
- Train machine learning models
- Compare model performance

---

## 📊 Dataset

The dataset contains 500 rows with the following features:

- pH
- Temperature
- Taste
- Odor
- Fat
- Turbidity
- Colour
- Quality (Target variable: 0 = Bad, 1 = Good)

---

## ⚙️ Technologies Used

- Python 🐍
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📈 Exploratory Data Analysis (EDA)

We analyzed relationships between features and milk quality:

- pH vs Quality (Boxplot)
- Protein vs Quality
- Fat vs Quality
- Correlation heatmap of all variables

These visualizations help identify which features influence milk quality most.

---

## 🤖 Machine Learning Models

### 1. Random Forest Classifier 🌲
- Ensemble learning method
- Uses multiple decision trees
- Handles non-linear relationships well

### 2. Support Vector Machine (SVM) ⚡
- Uses a linear kernel
- Works best with scaled data
- Good for high-dimensional classification

---

## 🧪 Model Training Process

1. Load dataset
2. Split into features (X) and target (y)
3. Train-test split (80% train, 20% test)
4. Train models:
   - Random Forest
   - SVM (with StandardScaler)
5. Evaluate using:
   - Accuracy Score
   - Confusion Matrix
   - Classification Report

---

## 📊 Model Evaluation

Both models are evaluated and compared:

| Model            | Accuracy |
|------------------|----------|
| Random Forest    | Higher | 0.99
| SVM              | Lower| 0.75

> The final result depends on dataset split and hyperparameters.

---

## 📉 Confusion Matrix

Visual representation of correct and incorrect predictions for both models helps evaluate performance beyond accuracy.

---

## 🔮 Sample Prediction

The model can predict milk quality based on new input:

```python
input_data = (4.35, 3.57, 5.12, 9.27, 1.03, 6.69)
