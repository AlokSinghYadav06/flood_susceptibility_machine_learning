# 🌊 Flood Susceptibility Prediction using Machine Learning

_Analyzing environmental and infrastructural factors to predict flood probability and support disaster management decisions._

---

## 📌 Table of Contents
- [Overview](#overview)  
- [Problem Statement](#problem-statement)  
- [Dataset](#dataset)  
- [Tools & Technologies](#tools--technologies)  
- [Project Structure](#project-structure)  
- [Methods](#methods)  
- [Key Insights](#key-insights)  
- [Output & Visualizations](#output--visualizations)  
- [How to Run This Project](#how-to-run-this-project)  
- [Results & Conclusion](#results--conclusion)  
- [Future Work](#future-work)   
- [Learnings](#learnings)  

---

## 📖 Overview
Flood prediction is a critical application in disaster management. This project builds a machine learning pipeline to analyze environmental and infrastructural factors and estimate flood probability. It helps authorities take preventive measures and minimize damage.

---

## ❗ Problem Statement
Floods cause severe damage to life, infrastructure, and the environment. The goal of this project is to develop a predictive model that can identify flood-prone conditions based on multiple influencing factors.

---

## 📊 Dataset
- **Name:** Flood Prediction Dataset  
- **Source:** Kaggle  
- **Records:** ~42,000  
- **Features:** 13 input features  
- **Target Variable:** `FloodProbability`  

---

## 🛠️ Tools & Technologies
- **Programming Language:** Python  
- **Libraries:**  
  - Pandas, NumPy  
  - Scikit-learn  
  - Matplotlib, Seaborn  
- **Environment:** Jupyter Notebook / Python Scripts  

---
## 📁 Project Structure

<img width="8192" height="1170" alt="Data Pipeline for Flood-2026-04-30-102147" src="https://github.com/user-attachments/assets/65effd31-d64f-4fbe-8858-bb9eb5af2f60" />

---

## ⚙️ Methods
### 🔹 Data Preprocessing
- Removed rows with missing target values  
- Filled missing values using mean imputation  
- Standardized features using StandardScaler  
- Removed outliers using IQR method  

### 🔹 Feature Selection
- Selected top 13 important features using SelectKBest  

### 🔹 Model Training
- Train/Test Split: **70% / 30%**  
- Cross-validation using RandomizedSearchCV  
  - KNN → CV = 5  
  - Random Forest → CV = 3  

### 🔹 Algorithms Used
- Logistic Regression (Baseline model)  
- K-Nearest Neighbors (KNN)  
- Random Forest (Best performing model)  

### 🔹 Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1-score  
- Confusion Matrix  
- ROC-AUC Score  

---

## 🔍 Key Insights
- Random Forest achieved the best performance  
- KNN improved significantly after tuning  
- Logistic Regression provided baseline results  
- Feature selection and preprocessing improved model accuracy  
- Strong correlations exist among environmental variables  

---

## 📊 Output & Visualizations
- Correlation heatmaps  
- Histograms and boxplots  
- Confusion matrices  
- Model performance comparison  

---

## ▶️ How to Run This Project

### 1. Clone the repository
git clone https://github.com/your-AlokSinghYadav06/flood_susceptibility_machinelearning.git

cd flood flood_susceptibility_machinelearning

### 2. Install dependencies
pip install -r requirements.txt

### 3. Run the project
python main.py

---

## 📊 Results & Conclusion
- Logistic Regression: Baseline performance  
- KNN: Improved with hyperparameter tuning  
- Random Forest: Best model (~90% accuracy)  
- Proper preprocessing and feature engineering were critical for success  

---

## 🔮 Future Work
- Implement Deep Learning models (MLP, LSTM)  
- Integrate real-time environmental data  
- Develop a live dashboard for flood alerts  
- Deploy as a web-based prediction system  

---

## 📚 Learnings
- Importance of preprocessing and feature selection  
- Model comparison and trade-offs  
- Role of validation in ML models  
- Real-world application of machine learning in disaster management  

---
