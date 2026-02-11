 PCA: Dimensionality Reduction
📌 Overview
This project demonstrates the use of Principal Component Analysis (PCA) for dimensionality reduction on the Sklearn Digits dataset.

The task evaluates how reducing feature dimensions affects classification performance using Logistic Regression.

🎯 Objective
The objectives of this task are:

Apply PCA to reduce high-dimensional data

Analyze explained variance

Determine optimal number of principal components

Compare model performance before and after PCA

Visualize reduced data in 2D space

📊 Dataset Information
Dataset: Sklearn Digits Dataset

Samples: 1797 handwritten digit images

Original Features: 64 (8×8 pixel values)

Target Classes: Digits 0–9

Each image is flattened into 64 numerical features representing pixel intensities.

🛠 Tools & Libraries Used
Python

NumPy

Matplotlib

Seaborn

Scikit-learn

⚙️ Steps Performed
Loaded the Digits dataset

Applied StandardScaler for feature scaling

Applied PCA with different component values

Generated cumulative explained variance plot

Selected optimal number of components (30)

Reduced dataset dimensionality

Trained Logistic Regression on:

Original dataset

PCA-reduced dataset

Compared accuracy results

Visualized 2D PCA projection

📈 Explained Variance Analysis
The cumulative explained variance plot was used to determine how many components retain most of the information.

Around 30 components retain the majority of variance.

This significantly reduces dimensionality while preserving predictive power.

📊 Model Performance Comparison
Model	Feature Count	Accuracy
Logistic Regression (Original)	64	High
Logistic Regression (PCA)	30	Slightly lower / Similar

The PCA-reduced model maintains comparable accuracy while reducing computational complexity.

📉 2D PCA Visualization
A 2D PCA projection was plotted to visualize digit clusters.

The visualization shows:

Clear separation between many digit classes

Some overlap due to dimensional compression

🧠 Key Concepts Learned
Principal Component Analysis (PCA)

Explained Variance Ratio

Dimensionality Reduction

Variance Trade-off

Impact of PCA on classification performance

📁 Repository Structure
arduino
Copy code
PCA-Dimensionality-Reduction/
│
├── PCA_Dimensionality_Reduction.ipynb
├── explained_variance_plot.png
├── pca_2d_visualization.png
└── README.md
🔍 Variance Trade-Off
Reducing dimensions decreases computational cost and model complexity, but excessive reduction may lead to information loss.

Choosing the optimal number of components balances:

Performance

Efficiency

Interpretability

✅ Conclusion
PCA successfully reduced the dataset dimensionality from 64 to 30 features while maintaining high classification accuracy.

This task demonstrates how dimensionality reduction can improve efficiency without significantly affecting predictive performance.
