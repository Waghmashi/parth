# Credit Card Customer Segmentation — Unsupervised Learning

This project follows the Red & White Skill Education Practical Exam — Unsupervised Learning Set C.

## Dataset
`CC GENERAL.csv` — Credit Card Dataset for Clustering:
https://www.kaggle.com/datasets/arjunbhasin2013/ccdata

## Files
- `CreditCardSegmentation_UnsupervisedLearning.ipynb` — executed notebook with code, explanations, tables and plots
- `CC GENERAL.csv` — source dataset
- `cc_scaler.pkl` — fitted StandardScaler
- `cc_segmentation_model.pkl` — fitted K-Means model
- `model_metadata.json` — feature order, transformation columns, cap limits and persona mapping
- `summary_report.md` — project summary
- `requirements.txt` — Python dependencies

## Run
1. Keep the notebook and CSV in the same folder.
2. Install dependencies:
   `pip install -r requirements.txt`
3. Open the notebook in Jupyter Notebook or JupyterLab.
4. Run all cells from top to bottom.

## Method
Exploratory analysis, behavioural feature engineering, outlier capping, log transformation and standardisation are followed by K-Means, Agglomerative Hierarchical Clustering and DBSCAN. The notebook compares internal clustering metrics and gives business-oriented interpretations.

## Important note
Hierarchical dendrogram and linkage comparisons use a reproducible sample of up to 2,500 rows to control quadratic memory use. K-Means and DBSCAN are applied to the full cleaned dataset. Review the notebook's actual output tables before reporting which algorithm performed best.