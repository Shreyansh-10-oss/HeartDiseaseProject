# 🫀 Heart Disease Prediction App

A machine learning web application built with **Streamlit** that predicts the risk of heart disease based on clinical parameters using a **K-Nearest Neighbors (KNN)** classifier.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Demo](#demo)
- [Features](#features)
- [Project Structure](#project-structure)
- [Dataset](#dataset)
- [Model](#model)
- [Installation](#installation)
- [Usage](#usage)
- [Input Parameters](#input-parameters)
- [Technologies Used](#technologies-used)
- [Author](#author)

---

## 🔍 Overview

This project predicts whether a patient is at **high or low risk of heart disease** based on health indicators such as age, cholesterol, blood pressure, and ECG results. The model is trained on a real-world heart disease dataset and deployed as an interactive web app.

---

## ✨ Features

- Interactive web UI built with Streamlit
- Real-time prediction with a single click
- Accepts 11 clinical input parameters
- Uses a pre-trained KNN model with feature scaling
- Clear visual output — ✅ Low Risk or ⚠️ High Risk

---

## 📁 Project Structure

```
HeartDiseaseProject/
│
├── app.py                    # Streamlit web application
├── HeartdiseaseFinal.ipynb   # Jupyter notebook (EDA, training, evaluation)
├── heart.csv                 # Dataset used for training
├── KNN_heart.pkl             # Saved KNN model
├── scaler.pkl                # Saved StandardScaler
├── columns.pkl               # Saved feature column names
└── README.md                 # Project documentation
```

---

## 📊 Dataset

- **File:** `heart.csv`
- **Source:** [UCI Heart Disease Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)
- **Rows:** ~918 patient records
- **Target Column:** `HeartDisease` (1 = Disease, 0 = No Disease)

---

## 🤖 Model

| Property       | Detail                        |
|----------------|-------------------------------|
| Algorithm      | K-Nearest Neighbors (KNN)     |
| Preprocessing  | StandardScaler + One-Hot Encoding |
| Saved Files    | `KNN_heart.pkl`, `scaler.pkl`, `columns.pkl` |

The model was trained and evaluated in `HeartdiseaseFinal.ipynb`.

---

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/HeartDiseaseProject.git
   cd HeartDiseaseProject
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install streamlit pandas scikit-learn joblib
   ```

---

## 🚀 Usage

Run the Streamlit app locally:

```bash
streamlit run app.py
```

Then open your browser at `http://localhost:8501`

---

## 🧾 Input Parameters

| Parameter               | Type       | Description                          |
|------------------------|------------|--------------------------------------|
| Age                    | Slider     | Patient age (18–100)                 |
| Sex                    | Dropdown   | M / F                                |
| Chest Pain Type        | Dropdown   | ATA, NAP, TA, ASY                    |
| Resting Blood Pressure | Number     | In mm Hg (80–200)                    |
| Cholesterol            | Number     | In mg/dL (100–600)                   |
| Fasting Blood Sugar    | Dropdown   | > 120 mg/dL: 0 or 1                  |
| Resting ECG            | Dropdown   | Normal, ST, LVH                      |
| Max Heart Rate         | Slider     | 60–220 bpm                           |
| Exercise-Induced Angina| Dropdown   | Y / N                                |
| Oldpeak                | Slider     | ST Depression (0.0–6.0)              |
| ST Slope               | Dropdown   | Up, Flat, Down                       |

---

## 🛠️ Technologies Used

- **Python 3.x**
- **Streamlit** — Web UI
- **Pandas** — Data manipulation
- **Scikit-learn** — ML model & preprocessing
- **Joblib** — Model serialization
- **Jupyter Notebook** — Exploration & training

---

## 👤 Author

**Akarsh**

Feel free to ⭐ star the repo if you found it helpful!
