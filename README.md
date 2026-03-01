# Amazon Customer Segmentation Analysis 📊

Customer segmentation on 50,000 Amazon sales records using unsupervised machine learning to identify high-value customer behaviors and sales patterns.

## 📁 Data Source
[Amazon Sales Dataset by Ali Hussain](https://www.kaggle.com/datasets/aliiihussain/amazon-sales-dataset)

## 🔍 Methodology
This project follows an exploratory approach — clustering first to understand the data, then determining what insights can be extracted.

### Model Comparison
| Model | Clusters Found | Silhouette Score | Selected |
|-------|---------------|-----------------|---------|
| K-Means | 3 | 0.43 ✅ (above 0.4 threshold) | ✅ Yes |
| DBSCAN | 2 | - | ❌ Less informative |
| Hierarchical | - | - | ❌ Not scalable for 50k rows |

**K-Means selected** as final model because it produced the most meaningful and actionable segmentation.

## 💡 Key Insights
* **Premium Buyers** → highest revenue, higher price point
* **Regular Buyers** → mid-range spending, stable revenue
* **Budget Buyers** → high volume, lower price point
* **Ratings** are consistent (4.0+) across all segments

## 🛠️ Tech Stack
Pandas, NumPy, Scikit-Learn, Seaborn, Matplotlib, Kneed, SciPy

## ⚙️ How to Run
1. Clone this repo
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebook/` in Jupyter or VSCode
4. Run `01_preprocessing.ipynb` → `02_clustering_lab.ipynb` → `03_visualization.ipynb`

## 💻 Environment
Tested on Apple M1 16GB — Silhouette Score computation (50k rows) completed in ~2 minutes.
