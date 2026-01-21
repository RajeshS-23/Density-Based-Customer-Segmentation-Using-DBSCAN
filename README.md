# Customer Segmentation Using DBSCAN Clustering Algorithm

This project applies the DBSCAN (Density-Based Spatial Clustering of
Applications with Noise) algorithm to segment mall customers based on their
annual income and spending score. The objective is to identify natural
customer groups and detect outliers in the data.

---

## Project Description

The Mall Customers dataset is analyzed using basic exploratory steps followed
by unsupervised clustering. DBSCAN is used because it can identify clusters
of arbitrary shape and automatically detect noise points. The clustering
results are visualized using a scatter plot.

---

## Dataset Information

- Dataset: Mall Customers Dataset
- Features used for clustering:
  - Annual Income (k$)
  - Spending Score (1–100)
- Additional feature:
  - Gender (encoded as numerical values)

---

## Tools and Libraries Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

---

## Workflow

1. Load and inspect the dataset
2. Perform basic data checks and analysis
3. Encode categorical feature (Gender)
4. Select relevant features for clustering
5. Apply DBSCAN clustering
6. Extract cluster labels and noise points
7. Visualize clusters using scatter plot

---

## Clustering Model

- Algorithm: DBSCAN
- Distance metric: Euclidean
- Parameters:
  - eps = 9
  - min_samples = 5
- Learning type: Unsupervised

---

## Visualization

A scatter plot of Annual Income vs Spending Score is used to display customer
clusters. Noise points are automatically identified by the DBSCAN algorithm.

---

## How to Run the Project

1. Clone or download the repository
2. Install required libraries
   ```bash
   pip install pandas numpy scikit-learn matplotlib
