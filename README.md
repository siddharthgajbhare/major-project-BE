# DBSCAN

DBSCAN (Density-Based Spatial Clustering of Applications with Noise) is an unsupervised machine learning algorithm used for clustering data points based on their density.

## 📌 About

DBSCAN groups together data points that are closely packed and marks points in low-density regions as **noise/outliers**.

## ⚙️ Parameters

* **eps** – Maximum distance between two points to be considered neighbors.
* **min_samples** – Minimum number of points required to form a dense region.

## 🔑 Key Features

* Does not require the number of clusters in advance.
* Can detect outliers and noise.
* Can find clusters of different shapes.
* Works well with spatial and non-linear data.

## 🧠 How It Works

1. Select a data point.
2. Find all points within the `eps` distance.
3. Check whether enough points exist using `min_samples`.
4. Form and expand a cluster.
5. Mark points that do not belong to any cluster as noise.

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn

## 📊 Example

```python
from sklearn.cluster import DBSCAN

model = DBSCAN(eps=0.5, min_samples=5)
labels = model.fit_predict(X)

print(labels)
```

A label of **-1** represents a noise/outlier point.

## 📈 Advantages

* No need to specify the number of clusters.
* Detects noise automatically.
* Suitable for irregularly shaped clusters.

## ⚠️ Limitations

* Choosing the correct `eps` value can be difficult.
* Performance may decrease for high-dimensional data.
* Not ideal when clusters have very different densities.

## 👨‍💻 Author

**Siddharth Gajbhare**

---

⭐ If you find this useful, consider giving the repository a star!
