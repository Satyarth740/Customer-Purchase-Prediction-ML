# Customer Purchase Prediction using Machine Learning

## 📌 Project Overview
This project focuses on predicting whether a customer will purchase a product or service based on their demographic and behavioral data using machine learning classification algorithms.

The objective is to understand the end-to-end machine learning workflow including data preprocessing, exploratory data analysis, model building, evaluation, and comparison.

---

## 📊 Dataset Description
The dataset contains customer-related features such as:

- Age  
- Gender  
- Annual Income  
- Spending Score  
- Purchase (Target Variable: 1 = Purchased, 0 = Not Purchased)

The dataset was used to analyze customer behavior and train classification models.

---

## 🧠 Machine Learning Algorithms Used
The following classification algorithms were implemented and compared:

- **K-Nearest Neighbors (KNN)**
- **Random Forest Classifier**

---

## 🔍 Project Workflow
1. Data loading and understanding  
2. Data preprocessing (encoding and scaling)  
3. Exploratory Data Analysis (EDA)  
4. Train-test split  
5. Model training  
6. Model evaluation using performance metrics  
7. Model comparison and final selection  

---

## 📈 Model Performance Comparison

| Model          | Accuracy | Precision | Recall   | F1 Score |
|---------------|----------|-----------|----------|----------|
| KNN           | 0.95     | 1.00      | 0.8947   | 0.9444   |
| Random Forest | 1.00     | 1.00      | 1.0000   | 1.0000   |

---

## 🏆 Results & Observations
- Both models performed well on the dataset.
- **Random Forest achieved the highest performance across all metrics.**
- The high accuracy is due to strong relationships between input features and the target variable.
- In real-world scenarios with more complex and noisy data, such perfect performance may not occur.

---

## ✅ Final Model Selection
**Random Forest Classifier** was selected as the final model due to its superior performance in terms of accuracy, precision, recall, and F1-score.

---

## 🛠️ Tools & Technologies Used
- Python  
- Google Colab  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 🚀 How to Run the Project
1. Open the `.ipynb` file in Google Colab or Jupyter Notebook  
2. Upload the dataset (`customer_purchase_data.csv`)  
3. Run all cells sequentially  

---

## 🎯 Learning Outcomes
- Understanding of classification algorithms  
- Hands-on experience with data preprocessing and EDA  
- Model evaluation using multiple performance metrics  
- Practical exposure to machine learning project workflow  

---

## 📌 Author
Machine Learning Internship Project
