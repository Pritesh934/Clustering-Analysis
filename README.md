# 🍷 Clustering Analysis: Red Wine Quality

This project applies **Unsupervised Machine Learning** techniques to the **Red Wine Quality** dataset. The objective is to identify natural groupings and patterns among wine samples based on their physicochemical properties, without relying on the pre-existing quality labels.

## 📂 Project Overview

In this analysis, we explore the structure of the data to see if wines cluster together based on chemical characteristics (such as acidity, sugar, and alcohol levels) and whether these clusters correlate with wine quality.

**Key Objectives:**
1.  **Data Preprocessing**: cleaning the data and applying **Standard Scaling** to normalize the feature range.
2.  **Dimensionality Reduction**: Using **Principal Component Analysis (PCA)** to reduce the 11 feature dimensions into 2 or 3 principal components for easier visualization.
3.  **Clustering Implementation**:
    * **K-Means Clustering**: Partitioning the wines into distinct groups ($K$) based on feature similarity.
    * **Hierarchical Clustering**: Creating a dendrogram to visualize the hierarchical relationship between samples.
4.  **Evaluation**: Determining the optimal number of clusters using the **Elbow Method** and **Silhouette Analysis**.

## 📊 Dataset

The project uses the **Red Wine Quality** dataset (`winequality-red.csv`).

* **Description**: Contains physicochemical tests for red variants of the Portuguese "Vinho Verde" wine.
* **Features**:
    * `fixed acidity`, `volatile acidity`, `citric acid`
    * `residual sugar`, `chlorides`
    * `free sulfur dioxide`, `total sulfur dioxide`
    * `density`, `pH`, `sulphates`, `alcohol`
* **Target (Ignored for Clustering)**: `quality` (score between 0 and 10).

## 🛠️ Technologies & Libraries Used

The analysis is implemented in Python using a Jupyter Notebook. Key libraries include:

* **Pandas & NumPy**: For data manipulation and numerical operations.
* **Scikit-learn**:
    * `StandardScaler`: For normalizing the dataset.
    * `PCA`: For reducing dimensionality.
    * `KMeans`, `AgglomerativeClustering`: For performing the clustering.
    * `silhouette_score`: For evaluating cluster quality.
* **Matplotlib & Seaborn**: For visualizing clusters (scatter plots) and the Elbow curve.
* **SciPy**: For generating the Hierarchical Clustering dendrogram.

## 🧠 Methodology & Findings

1.  **Feature Scaling**: Since variables like `sulfur dioxide` (measured in mg/dm³) have much larger values than `density` (g/cm³), scaling was essential to prevent features with large magnitudes from dominating the distance calculations.
2.  **PCA Visualization**: Projecting the data onto 2 Principal Components preserved the most significant variance, allowing for a clear 2D scatter plot of the clusters.
3.  **Cluster Evaluation**:
    * The **Elbow Method** was used to find the "elbow" point in the Inertia graph, suggesting the optimal number of clusters (typically around 3 or 4 for this dataset).
    * **Silhouette Scores** were calculated to measure how well-separated the clusters are.
4.  **Analysis**: The resulting clusters revealed groups of wines with distinct profiles (e.g., "High Acid/Low Alcohol" vs. "Low Acid/High Alcohol"). Comparing these clusters to the original `quality` labels helps determine if chemical similarity aligns with perceived quality.

## 🚀 How to Run

1.  Clone this repository.
2.  Ensure you have the required libraries installed:
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn scipy
    ```
3.  Open the Jupyter Notebook:
    ```bash
    jupyter notebook
    ```
4.  Run the cells to perform the clustering analysis and view the visualizations.

> **Note**: Ensure the file `winequality-red.csv` is in the same directory as the notebook.
