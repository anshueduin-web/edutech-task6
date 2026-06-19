# Task 6: K-Nearest Neighbors (KNN)

## Internship Details
- **Organization:** Edutech Solution
- **Program:** Data Science Internship
- **Task:** Task 6 — K-Nearest Neighbors (KNN)

## Objective
Build a KNN classifier on Iris dataset and find
the optimal K value for best accuracy.

## Dataset Used
- **Name:** Iris Dataset (sklearn built-in)
- **Rows:** 150 | **Classes:** 3 (Setosa, Versicolor, Virginica)

## Tools & Libraries
Python, Pandas, Scikit-learn, Matplotlib, Seaborn

## Steps Performed
1. Loaded Iris dataset
2. Train/test split (80/20) and scaled features
3. Tested K values from 1 to 20
4. Plotted K vs Accuracy graph
5. Selected best K value
6. Trained final KNN model
7. Evaluated using classification report

## Key Findings
- Best K value found through testing
- High accuracy achieved (~95-100%)
- Small K = overfitting risk; Large K = underfitting risk

## Files
| File | Description |
|------|-------------|
| task6_knn.ipynb | Full notebook |
| k_vs_accuracy.png | K selection graph |
| accuracy_metrics.csv | Accuracy for each K |
| README.md | Documentation |

## Learning Outcome
Understood distance-based algorithms and how K value
selection affects model bias-variance tradeoff.
