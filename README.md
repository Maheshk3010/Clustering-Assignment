# Clustering Analysis using K-Means, Hierarchical, and DBSCAN

## Overview

This assignment focuses on understanding and implementing different clustering techniques using the EastWest Airlines dataset. The main objective is to explore how various clustering algorithms identify patterns in the data and group similar observations together.

## Dataset

Dataset used: **EastWestAirlines.xlsx**

The dataset contains information related to airline customers, which helps in identifying similar groups of customers based on their attributes.

## Steps Performed

### 1. Data Preprocessing

* Loaded the dataset and examined its structure.
* Checked for missing values.
* Detected potential outliers using boxplots and handled them using the IQR method.
* Applied feature scaling using **StandardScaler** to ensure that all features contribute equally during clustering.

### 2. Exploratory Data Analysis (EDA)

To understand the dataset and identify hidden patterns, several visualizations were created:

* Histograms to observe the distribution of features.
* Boxplots to detect outliers and understand data spread.
* Correlation heatmap to study relationships between variables.
* Additional visual analysis to understand potential clustering behavior.

### 3. K-Means Clustering

* Used the **Elbow Method** to determine the optimal number of clusters.
* Implemented the **K-Means algorithm**.
* Visualized clusters using scatter plots to understand the grouping of data points.

### 4. Hierarchical Clustering

* Generated a **dendrogram** to analyze hierarchical relationships among data points.
* Applied hierarchical clustering using linkage methods.
* Observed how clusters form at different levels.

### 5. DBSCAN Clustering

* Implemented the **DBSCAN algorithm**, which identifies clusters based on data density.
* Tuned parameters such as **eps** and **min_samples**.
* Identified core points, border points, and potential noise in the dataset.

### 6. Evaluation Metrics

To evaluate clustering performance:

* **Silhouette Score** was calculated to measure how well data points fit within their assigned clusters.
* Results were analyzed to understand clustering quality.

### 7. Cluster Interpretation

After generating clusters, the characteristics of each cluster were examined. Observations and insights were added as comments in the notebook to explain patterns found within the dataset.

## Tools and Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* SciPy

## Files Included

* Clustering_Assignment.ipynb
* EastWestAirlines.xlsx
* README.txt

## Conclusion

This assignment demonstrates how different clustering techniques can be applied to the same dataset to identify patterns and group similar observations. Each algorithm has its own strengths and behavior depending on the structure of the data.

Understanding and comparing these clustering methods helps in selecting the most appropriate technique for real-world data analysis tasks.

---
## Author

Mahesh Kale  


