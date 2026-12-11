# Intelligent-Employee-Attrition-Prediction-Early-Warning-System
An end-to-end Machine Learning project to predict employee attrition, identify employees at risk of leaving, and provide actionable HR insights using Python, Scikit-learn, FastAPI, and Streamlit.


# Intelligent Employee Attrition Prediction & Early Warning System

An end-to-end Machine Learning project designed to predict employee attrition, identify employees at risk of leaving, and generate actionable HR insights to support data-driven employee retention strategies.

## 🚀 Project Overview

Employee attrition is a major challenge for organizations, affecting productivity, recruitment costs, and workforce stability.

This project uses Machine Learning and data analytics to analyze employee-related data, identify patterns associated with employee turnover, and predict potential attrition risks.

The system combines data preprocessing, exploratory data analysis, machine learning, predictive pipelines, and interactive deployment to provide an end-to-end solution for HR analytics.

## 🎯 Key Objectives

- Predict employee attrition using Machine Learning.
- Identify employees who may be at risk of leaving.
- Perform Exploratory Data Analysis (EDA) to discover workforce patterns.
- Analyze important factors influencing employee turnover.
- Build a reusable Machine Learning prediction pipeline.
- Provide actionable insights to support HR decision-making.
- Develop an interactive application for employee attrition prediction.

## 🛠️ Tech Stack & Tools

### Programming Language
- Python

### Data Analysis & Manipulation
- Pandas
- NumPy

### Data Visualization
- Matplotlib
- Seaborn

### Machine Learning
- Scikit-learn
- Classification Algorithms
- Model Training & Evaluation
- Feature Engineering
- Feature Scaling
- Categorical Encoding
- Data Preprocessing
- Machine Learning Pipelines
- Predictive Modeling

### Backend Development & API
- FastAPI
- REST API Development
- Model Integration

### Frontend & Deployment
- Streamlit
- Interactive Data Applications

### Development Tools
- Jupyter Notebook
- VS Code
- Git
- GitHub
- CSV Data Files
- Python Pickle (.pkl) Model Serialization

## ⚙️ Project Workflow

1. **Data Collection:** Load employee attrition datasets for analysis.
2. **Data Cleaning:** Handle missing values, inconsistent data, and prepare datasets.
3. **Exploratory Data Analysis:** Identify trends, patterns, and relationships in employee data.
4. **Feature Engineering:** Prepare relevant features for Machine Learning.
5. **Data Preprocessing:** Apply encoding, scaling, and transformation techniques.
6. **Model Development:** Train and evaluate Machine Learning models.
7. **Pipeline Creation:** Build a reusable preprocessing and prediction pipeline.
8. **Model Serialization:** Save the trained pipeline for future predictions.
9. **API Development:** Integrate the prediction model with FastAPI.
10. **Interactive Application:** Use Streamlit to provide an accessible prediction interface.

## 📂 Project Structure

```text
Intelligent-Employee-Attrition-Prediction-Early-Warning-System/
│
├── Churn_Model.ipynb
├── Churn_Modelling.csv
├── Prediction.ipynb
├── churn_eda.ipynb
├── churn_clean_Data.csv
├── churn_pipeline.pkl
├── app.py
├── requirements.txt
└── README.md
```

## 📊 Key Features

- Employee attrition prediction.
- Exploratory data analysis and visualization.
- Data cleaning and preprocessing.
- Machine Learning pipeline implementation.
- Model persistence and reusability.
- FastAPI-based backend integration.
- Streamlit-based interactive application.
- Data-driven HR insights for employee retention.

## 💻 Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Harsh-Rajak/Intelligent-Employee-Attrition-Prediction-Early-Warning-System.git
```

**2. Navigate to the project directory**

```bash
cd Intelligent-Employee-Attrition-Prediction-Early-Warning-System
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the environment**

Mac/Linux:

```bash
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

## ▶️ Run the Application

Run the Streamlit application:

```bash
streamlit run app.py
```

If using the FastAPI backend, start it with:

```bash
uvicorn app:app --reload
```

*Note: Use the FastAPI command if `app.py` contains a FastAPI application. If Streamlit and FastAPI are implemented separately, use their respective entry-point files.*

## 💡 Business Impact

This project demonstrates how Machine Learning can help organizations move from reactive employee management to proactive workforce planning.

By identifying potential attrition risks and analyzing employee-related patterns, HR teams can make more informed decisions, investigate retention challenges, and develop targeted employee engagement strategies.

## 🔮 Future Enhancements

- Advanced Machine Learning model optimization.
- Explainable AI for understanding individual predictions.
- Real-time employee attrition monitoring.
- Automated HR alerts and notifications.
- Advanced interactive analytics dashboards.
- Cloud deployment and production integration.

## 👨‍💻 Author

**Harsh Rajak**

Aspiring AI & Data Science Engineer | Python Developer | Machine Learning Enthusiast

GitHub: https://github.com/Harsh-Rajak

---

⭐ If you find this project interesting, consider giving this repository a star!
