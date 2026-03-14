# Name: Umesh Dhakal
# Course: MSCS634
# Professor: Dr. Satish Penmatsa
# March 14, 2026
# Lab 5 – Clustering Techniques Using DBSCAN and Hierarchical Clustering

## Purpose of the Lab
- The goal of this lab was to practice clustering on the Wine dataset using Hierarchical and DBSCAN.  
- I standardized the data first because clustering depends on distance, and scaling matters.  
- I used PCA only to make the clusters easier to see on a 2D plot.

##  Key Insights and Observations
- Scaling + PCA helped a lot- After standardizing, the PCA scatter plots made it easier to see that the dataset has a few main groups instead of one big mixed cluster.  
- Hierarchical clustering was consistent- It always produced the number of clusters I selected (k). When I tested different k values, the PCA plots showed that higher k split clusters into smaller groups. In my results, k=3 looked like a natural split and matched the fact that the Wine dataset has 3 classes, and the metrics looked strong for that setting.  
- Dendrogram was useful- It showed how clusters merge step by step and helped support choosing a small number of clusters.  
- DBSCAN was parameter sensitive- With smaller `eps`, DBSCAN marked almost everything as noise (-1). When I increased `eps`, DBSCAN started forming clusters and noise decreased. The PCA plots made the noise points easy to spot because they were shown separately.

## Challenges 
-  My first DBSCAN tests produced 0 clusters (everything became noise). I fixed this by trying larger `eps` values and different `min_samples` until real clusters formed.
