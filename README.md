
# 🎶 Music Clustering Project

## 📌 Project Overview

The goal of this project is to group **similar songs** based on their audio characteristics using **unsupervised machine learning**. By analyzing features like **danceability, energy, loudness, tempo, and acousticness**, we can create clusters of songs that reflect underlying musical similarities.

This project can be used for:

* Music recommendation systems 🎧
* Playlist generation 🎵
* Understanding the structure of music data 📊

---

## 🗂 Dataset

We use the dataset: **`single_genre_artists.csv`** (or converted from `scaler_amazon_music.joblib`).

### Columns used:

* `danceability`
* `energy`
* `loudness`
* `speechiness`
* `acousticness`
* `instrumentalness`
* `liveness`
* `valence`
* `tempo`
* `duration_ms`

### Columns dropped:

* `track_name`
* `artist_name`
* `track_id`

---

## ⚙️ Approach

### 1. Data Preprocessing

* Load dataset into Pandas
* Handle missing values & duplicates
* Scale features using `StandardScaler`

### 2. Feature Selection

* Kept only audio-related features for clustering

### 3. Dimensionality Reduction (Optional)

* Applied **PCA** for visualization

### 4. Clustering Methods

* **K-Means Clustering** → Optimal `k` found using **Elbow Method** & **Silhouette Score**
* **Hierarchical Clustering** → Used Ward linkage on a sample
* **DBSCAN** (optional) → Detect outliers & arbitrary-shaped clusters

### 5. Evaluation

* **Silhouette Score**
* **Davies-Bouldin Index**
* **Inertia (for K-Means)**

### 6. Visualization

* Silhouette analysis plots
* 2D PCA scatter plots (clusters in green 🎨)
* Heatmaps of cluster feature means
* Bar plots showing cluster distribution

### 7. Final Analysis

* Added cluster labels back to the dataset
* Profiled clusters (e.g., “High energy party tracks” vs. “Chill acoustic songs”)
* Exported results to CSV

---

## 🚀 Installation & Setup

### 1. Clone the repository

```bash
git clone <your-repo-link>
cd music-clustering
```

### 2. Create virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate   # Mac
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the project

```bash
python music_clustering.py
```

Or, if you built a **Streamlit app**:

```bash
streamlit run app.py
```

---

## 📊 Results

* Identified **clear clusters** of songs with distinct characteristics.
* Example cluster interpretations:

  * 🎉 Cluster A → High danceability, high energy → “Party tracks”
  * 🎶 Cluster B → Low energy, high acousticness → “Chill acoustic songs”
* Visualizations highlight **differences across clusters**.

---

## 📦 Dependencies

* Python 3.8+
* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* plotly (if using interactive charts)
* streamlit (if building a web app)

---

## 📌 Future Enhancements

* Integrate Spotify API for real-time track data
* Build a **recommendation system** using cluster similarity
* Deploy the Streamlit app for public use



👉 Do you want me to also generate a **`requirements.txt`** file (so you can install everything with one command)?
