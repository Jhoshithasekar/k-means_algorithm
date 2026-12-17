# K-Means Clustering Using Python

## Project Overview

This project implements the K-Means Clustering algorithm using Python and Scikit-learn.

The model groups data points into three clusters based on the similarity of their numerical features. It also predicts which cluster a new data point belongs to and visualizes the results using Matplotlib.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-learn

## What is K-Means Clustering?

K-Means is an unsupervised machine learning algorithm that groups similar data points into clusters.

Unlike classification algorithms, K-Means does not require predefined class labels.

## Dataset

The project uses a manually created NumPy dataset containing 9 data points and 2 features.

| Feature 1 | Feature 2 |
|-----------|-----------|
| 1.0 | 1.0 |
| 1.5 | 1.5 |
| 2.0 | 1.0 |
| 5.0 | 5.0 |
| 5.5 | 5.5 |
| 6.0 | 5.0 |
| 9.0 | 1.0 |
| 9.5 | 1.5 |
| 10.0 | 1.0 |

## Machine Learning Workflow

1. **Import Libraries:** Import NumPy, Matplotlib, and KMeans from Scikit-learn.
2. **Create Dataset:** Store the data points in a NumPy array.
3. **Initialize Model:** Create a K-Means model with 3 clusters.
4. **Train Model:** Use `fit()` to group the data points.
5. **Display Cluster Labels:** Print the cluster assigned to each data point.
6. **Display Cluster Centers:** Print the coordinates of the centroids.
7. **Predict New Cluster:** Use `predict()` to assign a new data point to a cluster.
8. **Visualize Results:** Plot the clusters, centroids, and new data point using Matplotlib.

## Model Parameters

```python
kmeans = KMeans(
    n_clusters=3,
    random_state=42,
    n_init=10
)
```

- `n_clusters=3`: Groups the data into three clusters.
- `random_state=42`: Makes the results reproducible.
- `n_init=10`: Runs K-Means with 10 different centroid initializations and selects the best result based on inertia.

## New Data Point Prediction

```python
new_point = np.array([[0.906, 0.606]])
prediction = kmeans.predict(new_point)

print("Predicted cluster:")
print(prediction[0])
```

The model assigns the new point to the cluster with the nearest centroid.

## Data Visualization

The scatter plot displays:

- **Colored points:** Data points belonging to different clusters.
- **Red points:** Cluster centers (centroids).
- **Black star:** The new data point.

## Installation

Install the required libraries:

```bash
pip install numpy matplotlib scikit-learn
```

## How to Run

1. Clone the repository.
2. Open the project in Python or Google Colab.
3. Install the required libraries if necessary.
4. Run the Python code or notebook.
5. View the cluster labels, centroids, prediction, and scatter plot.

## Expected Results

- Nine data points grouped into three clusters.
- Coordinates of the three cluster centers.
- Predicted cluster for the new data point.
- A scatter plot showing the clustering results.

Note: Cluster numbers are identifiers. Cluster 0 is not necessarily the leftmost cluster.

## Learning Outcomes

- Understanding unsupervised machine learning.
- Understanding K-Means clustering.
- Learning the role of centroids.
- Training a clustering model using Scikit-learn.
- Predicting clusters for new data points.
- Visualizing clustering results using Matplotlib.

## Conclusion

This project demonstrates how K-Means Clustering can identify groups of similar data points without predefined labels. It also demonstrates how to assign new data points to existing clusters and visualize the results.
