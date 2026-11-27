# Implementation-of-K-Means-Clustering-for-Customer-Segmentation
## Name: S Madhumitha
## Reg No:212225040217
## AIM:
To write a program to implement the K Means Clustering for Customer Segmentation.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1.Load the Mall Customers dataset and select Annual Income and Spending Score as features.
2.Preprocess the data by scaling the selected features and determine the optimal number of clusters using the Elbow Method.
3.Apply the K-Means clustering algorithm to group customers into clusters and assign each customer a cluster label.
4.Visualize the clusters using a scatter plot and analyze the customer segments based on income and spending score.
## Program:
```
/*
Program to implement the K Means Clustering for Customer Segmentation.
Developed by: S Madhumitha
RegisterNumber: 212225040217
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

df = pd.read_csv('/content/Mall_Customers.csv')

print("Dataset:")
print(df.head())

print("\nDataset Information:")
print(df.info())

X = df[['Annual Income (k$)', 'Spending Score (1-100)']]

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

wcss = []

for i in range(1, 11):
    kmeans = KMeans(n_clusters=i, random_state=42, n_init=10)
    kmeans.fit(X_scaled)
    wcss.append(kmeans.inertia_)

plt.figure(figsize=(8, 5))
plt.plot(range(1, 11), wcss, marker='o')
plt.title('Elbow Method')
plt.xlabel('Number of Clusters')
plt.ylabel('WCSS')
plt.show()

kmeans = KMeans(n_clusters=5, random_state=42, n_init=10)
df['Cluster'] = kmeans.fit_predict(X_scaled)

print("\nCustomer Segmentation:")
print(df.head())

plt.figure(figsize=(8, 5))
sns.scatterplot(
    x=df['Annual Income (k$)'],
    y=df['Spending Score (1-100)'],
    hue=df['Cluster'],
    palette='viridis',
    s=100
)

plt.title('Customer Segmentation using K-Means')
plt.xlabel('Annual Income (k$)')
plt.ylabel('Spending Score (1-100)')
plt.legend(title='Cluster')
plt.show()

print("\nCluster Centers:")
print(kmeans.cluster_centers_)
*/
```

## Output:
<img width="1920" height="1020" alt="Screenshot 2026-11-27 090239" src="https://github.com/user-attachments/assets/e156fa2e-351b-4967-99db-fbbf342632c9" />
<img width="1920" height="1020" alt="Screenshot 2026-11-27 090248" src="https://github.com/user-attachments/assets/57f0d86f-36e3-40e9-ad58-8f593682c434" />
<img width="1920" height="1020" alt="Screenshot 2026-11-27 090257" src="https://github.com/user-attachments/assets/83e6f402-2a6a-4a73-9e4f-a49a76e26674" />
<img width="1920" height="1020" alt="Screenshot 2026-11-27 090306" src="https://github.com/user-attachments/assets/2952c2cc-d4cf-4407-babc-2ab147117974" />
<img width="1920" height="1020" alt="Screenshot 2026-11-27 090320" src="https://github.com/user-attachments/assets/d8eb71dc-8e43-4452-b612-d6dc6b73d350" />


## Result:
Thus the program to implement the K Means Clustering for Customer Segmentation is written and verified using python programming.
