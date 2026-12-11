# Diabetes Risk Predictor Using Machine Learning (SVM)

## Project Overview
This project is developed as part of **Task 1 – Machine Learning Internship at TRAINLYZE Technologies**.

The Diabetes Risk Predictor uses a **Support Vector Machine (SVM)** algorithm to predict diabetes outcomes based on patient health-related information.

An interactive web application is developed using **Gradio**, allowing users to enter patient details and receive model predictions.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Gradio
- Joblib

## Dataset
**PIMA Indians Diabetes Dataset**

The dataset contains patient information with the following features:
- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age
- Outcome (Target Variable)

## Project Workflow

1. Dataset Loading and Exploration
2. Exploratory Data Analysis (EDA)
3. Data Cleaning and Preprocessing
4. Handling Invalid Zero Values
5. Train-Test Split
6. Missing Value Imputation using Median
7. Feature Scaling using StandardScaler
8. SVM Model Training with Linear Kernel
9. Hyperparameter Tuning using GridSearchCV
10. Model Evaluation
11. Gradio Web Application Development

## Machine Learning Algorithm
**Support Vector Machine (SVM)**

A Linear Support Vector Classifier is used to classify diabetes outcomes.

GridSearchCV is applied to identify the best hyperparameter.

## Model Evaluation
The model is evaluated using:
- Accuracy
- Precision
- Recall
- Sensitivity
- Specificity
- Confusion Matrix

## Gradio Web Application Features
- User-friendly interface
- Patient health information input
- Diabetes outcome prediction
- Interactive prediction button
- Instant prediction results

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Open the Google Colab notebook.
4. Upload the `diabetes.csv` dataset.
5. Run all notebook cells sequentially.
6. Launch the Gradio application.
7. Enter patient details and click the prediction button.

## Project Files

- `Diabetes_Risk_Predictor_SVM.ipynb` – Complete project notebook.
- `requirements.txt` – Required Python libraries.
- `README.md` – Project documentation.
- `outputs/diabetes_svm_model.joblib` – Saved model and preprocessing objects.
- `outputs/evaluation_results.csv` – Model evaluation results.
- `outputs/confusion_matrix.png` – Confusion matrix visualization.

## Internship

**Organization:** TRAINLYZE Technologies  
**Task:** Task 1 – Diabetes Risk Predictor  
**Domain:** Machine Learning

## Disclaimer
This project is developed for educational and internship purposes only. Its predictions are not medical diagnoses and should not be used as a substitute for professional medical advice.

---

**Thank you, TRAINLYZE Technologies, for this learning opportunity!**
