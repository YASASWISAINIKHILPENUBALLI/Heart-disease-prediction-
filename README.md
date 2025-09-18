Heart Disease Prediction Dataset

📖 Overview

This dataset contains patient medical records used for predicting the presence of heart disease. It is a structured dataset with numerical and categorical features commonly used in machine learning and data science tasks, particularly in healthcare analytics.

The dataset is based on clinical attributes such as age, sex, chest pain type, cholesterol level, resting blood pressure, maximum heart rate, and more. The target column indicates whether the patient has heart disease (1) or not (0).


---

📂 Dataset Information

Columns

Column	Description	Type	Example

age	Age of the patient (years)	Integer	63
sex	Sex of the patient (1 = male, 0 = female)	Categorical	1
cp	Chest pain type (0–3) <br> 0 = typical angina <br> 1 = atypical angina <br> 2 = non-anginal pain <br> 3 = asymptomatic	Categorical	3
trestbps	Resting blood pressure (mm Hg)	Integer	145
chol	Serum cholesterol (mg/dl)	Integer	233
fbs	Fasting blood sugar (1 = true if > 120 mg/dl, else 0)	Categorical	1
restecg	Resting electrocardiographic results <br> 0 = normal <br> 1 = ST-T abnormality <br> 2 = left ventricular hypertrophy	Categorical	0
thalach	Maximum heart rate achieved	Integer	150
exang	Exercise-induced angina (1 = yes, 0 = no)	Categorical	0
oldpeak	ST depression induced by exercise relative to rest	Float	2.3
slope	Slope of the peak exercise ST segment <br> 0 = upsloping <br> 1 = flat <br> 2 = downsloping	Categorical	0
ca	Number of major vessels (0–3) colored by fluoroscopy	Integer	0
thal	Thalassemia (0–3) <br> 1 = normal <br> 2 = fixed defect <br> 3 = reversible defect	Categorical	1
target	Heart disease presence (1 = disease, 0 = no disease)	Binary	1



---

📊 Dataset Size

Rows: ~303 (depending on version used)

Columns: 14



---

⚡ Usage

This dataset is widely used for:

Classification tasks (predicting heart disease)

Machine learning model training & evaluation

Statistical analysis of health risk factors


Example tasks:

Logistic Regression

Decision Trees / Random Forests

Support Vector Machines (SVM)

Neural Networks

Exploratory Data Analysis (EDA)



---

🔧 How to Use

import pandas as pd

# Load the dataset
df = pd.read_csv("heart_disease.csv")

# Display first 5 rows
print(df.head())

# Check class distribution
print(df['target'].value_counts())


---

📑 References

This dataset is a version of the Cleveland Heart Disease Dataset, available from the UCI Machine Learning Repository. It has been used in numerous research papers and machine learning experiments.


