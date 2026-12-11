# Intelligent Customer Churn Prediction & Early Warning System

An end-to-end Machine Learning project designed to predict customer churn, identify customers at risk of leaving, and generate actionable business insights to support data-driven customer retention strategies.

## 🚀 Project Overview

Customer churn is a major challenge for businesses, affecting revenue, customer relationships, and long-term business growth.

This project uses Machine Learning and data analytics to analyze customer-related data, identify patterns associated with customer churn, and predict potential customer loss.

The system combines data preprocessing, exploratory data analysis, machine learning, predictive pipelines, and interactive deployment to provide an end-to-end solution for customer churn analysis and prediction.

## 🎯 Key Objectives

- Predict customer churn using Machine Learning.
- Identify customers who may be at risk of leaving.
- Perform Exploratory Data Analysis (EDA) to discover customer behavior patterns.
- Analyze important factors influencing customer churn.
- Build a reusable Machine Learning prediction pipeline.
- Provide actionable insights to support business decision-making.
- Develop an interactive application for customer churn prediction.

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

1. **Data Collection:** Load customer churn datasets for analysis.
2. **Data Cleaning:** Handle missing values, inconsistent data, and prepare datasets.
3. **Exploratory Data Analysis:** Identify trends, patterns, and relationships in customer data.
4. **Feature Engineering:** Prepare relevant features for Machine Learning.
5. **Data Preprocessing:** Apply encoding, scaling, and transformation techniques.
6. **Model Development:** Train and evaluate Machine Learning models.
7. **Pipeline Creation:** Build a reusable preprocessing and prediction pipeline.
8. **Model Serialization:** Save the trained pipeline for future predictions.
9. **API Development:** Integrate the prediction model with FastAPI.
10. **Interactive Application:** Use Streamlit to provide an accessible prediction interface.

## 📂 Project Structure

```text
Intelligent-Customer-Churn-Prediction-Early-Warning-System/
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

- Customer churn prediction.
- Exploratory data analysis and visualization.
- Data cleaning and preprocessing.
- Machine Learning pipeline implementation.
- Model persistence and reusability.
- FastAPI-based backend integration.
- Streamlit-based interactive application.
- Data-driven business insights for customer retention.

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

This project demonstrates how Machine Learning can help businesses move from reactive customer management to proactive customer retention.

By identifying potential churn risks and analyzing customer behavior patterns, businesses can make more informed decisions, understand customer needs, improve customer experiences, and develop targeted retention strategies.

## 🔮 Future Enhancements

- Advanced Machine Learning model optimization.
- Explainable AI for understanding individual predictions.
- Real-time customer churn monitoring.
- Automated customer retention alerts and notifications.
- Advanced interactive analytics dashboards.
- Cloud deployment and production integration.

## 👨‍💻 Author

**Harsh Rajak**

Aspiring AI & Data Science Engineer | Python Developer | Machine Learning Enthusiast

GitHub: [https://github.com/Harsh-Rajak](https://github.com/Harsh-Rajak)

---

⭐ If you find this project interesting, consider giving this repository a star!
