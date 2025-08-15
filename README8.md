# Mall Customer Segmentation using K-Means

# Overview
This project applies K-Means Clustering to the Mall Customers dataset to segment customers into distinct groups based on Age, Annual Income, and Spending Score.The project uses PCA for 2D visualization, Elbow Method for optimal cluster selection, and evaluates results using the Silhouette Score.

# Steps Performed
1.Load Dataset
-Imported the Mall_Customers.csv dataset.
-Selected key features: Age, Annual Income, and Spending Score.
2.Data Visualization 
-Used Principal Component Analysis (PCA) to reduce 3D feature space to 2D for visualization.
3.Elbow Method
-Computed Within-Cluster Sum of Squares (WCSS) for K = 2 to 10.
-Plotted WCSS vs. number of clusters to identify the elbow point.
4.K-Means Clustering
-Applied K-Means with the chosen K (K=5).
-Assigned cluster labels to each customer.
5.Cluster Visualization
-Plotted customer clusters in 2D space using PCA.
-Used color-coding to differentiate segments.
-Marked cluster centroids with black “X”.
6.Evaluation
-Calculated Silhouette Score to measure clustering quality.

# Results
-Identified distinct customer segments based on spending,behavior and income.
-Achieved a Silhouette Score of 0.408 indicating the clusters are reasonably well separated.
