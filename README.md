# 🧠 SkillCraft Task 02 – Customer Segmentation Using K-Means Clustering

This project is part of my internship at **SkillCraft Technology**. The goal is to implement a **K-Means Clustering algorithm** to segment mall customers based on their demographics and purchasing behavior.

## 📌 Objective

To group customers into clusters based on:
- Age
- Annual Income
- Spending Score

This allows businesses to identify different types of customers and target them with tailored marketing strategies.

## 📁 Dataset

**Mall Customer Segmentation Data**  
- Source: Kaggle  
- Format: CSV  
- Columns: `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`

## 🛠️ Tools & Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 📊 Key Steps

1. **Data Preprocessing**
   - Handling missing values (if any)
   - Data visualization for pattern observation

2. **Finding Optimal Clusters**
   - Using the Elbow Method to choose the ideal number of clusters

3. **Model Training**
   - Applying the KMeans algorithm to segment customers

4. **Visualization**
   - Plotting clusters with meaningful labels for interpretation

## 📈 Output

The model grouped customers into **distinct clusters** (e.g., High Income-Low Spending, Low Income-High Spending, etc.).  
These clusters help in understanding customer types and their behaviors.

