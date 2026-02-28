# TRONIXIA_ML_04
# Customer Segmentation using K-Means Clustering

## Overview
This project performs customer segmentation using unsupervised machine learning techniques. The objective is to group customers into distinct segments based on their income and spending behavior to support data-driven marketing strategies.

Clustering was implemented using the K-Means algorithm with proper feature scaling and cluster validation.

---

## Dataset
- Dataset: Mall Customers Dataset
- Records: 200 customers
- Features used:
  - Annual Income (k$)
  - Spending Score (1-100)

These features represent customer purchasing capacity and spending behavior.

---

## Methodology

### 1. Data Preprocessing
- Selected relevant numerical features
- Applied StandardScaler to normalize features
- Ensured fair distance-based clustering

### 2. Optimal Cluster Selection
- Used the Elbow Method to determine the optimal number of clusters
- Identified K = 5 as the optimal value

### 3. Clustering Algorithm
- Implemented K-Means clustering
- Assigned each customer to a cluster
- Added cluster labels to the dataset

### 4. Visualization
- Visualized clusters using:
  - 2D scatter plot (Income vs Spending Score)
  - PCA projection for dimensionality reduction and clearer separation

---

## Results

Five distinct customer segments were identified:

- High Income – High Spending (Premium Customers)
- High Income – Low Spending (Potential Upsell Segment)
- Low Income – High Spending (Impulsive Buyers)
- Low Income – Low Spending (Budget Segment)
- Mid Income – Moderate Spending (Average Customers)

The PCA visualization confirmed strong cluster separation, indicating meaningful grouping structure.

---

## Business Insights

Customer segmentation enables:

- Targeted marketing campaigns
- Personalized offers and loyalty programs
- Improved customer retention strategies
- Better allocation of marketing resources

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Key Learning Outcomes

- Applied unsupervised learning techniques
- Implemented feature scaling for distance-based algorithms
- Determined optimal cluster count using Elbow Method
- Used PCA for visualization and dimensionality reduction
- Translated clustering results into business insights

---

## Conclusion

This project demonstrates practical application of K-Means clustering for real-world customer segmentation. The workflow follows industry-aligned best practices, including preprocessing, validation, visualization, and business interpretation.
