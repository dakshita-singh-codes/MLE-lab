# MLE Lab Practicals — Unit 1 to Unit 4

This folder contains seven Jupyter notebooks corresponding to the practical tasks shown in the provided lab/CA tracker.

## Folder structure
- `notebooks/` — one `.ipynb` per practical
- `datasets/` — CSV datasets used by the notebooks

## Practical list
1. Linear Regression — from scratch and Scikit-learn
2. Logistic Regression
3. Decision Trees — CART (Gini) and ID3-style entropy
4. SVM and KNN
5. CNN on MNIST
6. PCA and t-SNE
7. K-Means and DBSCAN

## How to run
1. Extract the ZIP.
2. Open the folder in Jupyter Notebook or upload the notebooks and `datasets` folder to Google Drive/Colab.
3. Run notebooks from top to bottom.
4. Keep the relative folder structure unchanged so CSV paths work.

## Install common dependencies
```bash
pip install numpy pandas matplotlib scikit-learn jupyter tensorflow
```

## Notes
- The CNN notebook downloads MNIST through Keras the first time it runs; internet access is required for that download.
- The decision-tree notebook uses Scikit-learn's entropy criterion as an ID3-style demonstration. It is not a full original ID3 implementation.
- CSV data is included for all practicals that use tabular data.
- These are educational starter notebooks; verify the output and adapt them to your teacher's exact lab format before submission.
