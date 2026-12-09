# Traditional Machine Learning: Study Notes

## 1. What Is Traditional ML?

**Machine Learning (ML)** is a way of getting computers to learn patterns from data instead of being told explicit rules.

**Traditional ML** (also called classical ML) refers to the family of algorithms that came before deep learning took over: linear models, decision trees, SVMs, k-NN, clustering, and so on. These methods usually:

- work well on **structured / tabular data** (rows and columns)
- need **manual feature engineering** (humans decide which input features matter)
- train quickly on **small to medium datasets**
- are easier to **interpret and explain** than deep neural networks

**Simple contrast:**

| Traditional programming | Machine learning |
|---|---|
| Data + Rules → Answers | Data + Answers → Rules (the model) |

---

## 2. Traditional ML vs Deep Learning

| Aspect | Traditional ML | Deep Learning |
|---|---|---|
| Best data type | Tabular, structured | Images, audio, text, video |
| Data needed | Small to medium | Large |
| Features | Hand-crafted by humans | Learned automatically |
| Compute | CPU is usually enough | GPUs often needed |
| Training time | Seconds to minutes | Hours to days |
| Interpretability | Often high | Often low ("black box") |
| Examples | Linear regression, random forest, XGBoost | CNNs, transformers, LLMs |

**Note:** On tabular business data, gradient boosting (XGBoost, LightGBM) still often beats deep learning.

---

## 3. Types of Machine Learning

### 3.1 Supervised Learning
Learn from **labeled data** (input → known output).
- **Classification:** predict a category (spam / not spam, fraud / not fraud).
- **Regression:** predict a number (house price, sales next month).

### 3.2 Unsupervised Learning
Find structure in **unlabeled data**.
- **Clustering:** group similar items (customer segments).
- **Dimensionality reduction:** compress features (PCA).
- **Anomaly detection:** find unusual points.
- **Association rules:** "customers who buy X also buy Y".

### 3.3 Semi-Supervised Learning
A small amount of labeled data plus a lot of unlabeled data.

### 3.4 Reinforcement Learning
An agent learns by trial and error, getting rewards or penalties (games, robotics).

---

## 4. Key Algorithms

### 4.1 Regression
| Algorithm | Idea | Use when |
|---|---|---|
| **Linear Regression** | Fit a straight line/plane to predict a number | Relationship is roughly linear; need interpretability |
| **Ridge / Lasso / Elastic Net** | Linear regression with regularization to reduce overfitting | Many features; want feature selection (Lasso) |
| **Polynomial Regression** | Fit curves by adding powers of features | Mildly non-linear relationships |

### 4.2 Classification
| Algorithm | Idea | Use when |
|---|---|---|
| **Logistic Regression** | Linear model outputting a probability | Binary classification, strong baseline, explainable |
| **k-Nearest Neighbors (k-NN)** | Classify by the majority of the k closest points | Small data, simple baseline |
| **Naive Bayes** | Uses Bayes' theorem, assumes features are independent | Text classification, spam filters |
| **Support Vector Machine (SVM)** | Finds the widest-margin boundary between classes | Small/medium data, high-dimensional features |
| **Decision Tree** | A flowchart of if/else splits | Need a human-readable model |

### 4.3 Ensemble Methods
Combine many weak models into a strong one.
- **Bagging / Random Forest:** many trees trained on random samples, results averaged. Reduces variance.
- **Boosting (AdaBoost, Gradient Boosting, XGBoost, LightGBM, CatBoost):** trees built one after another, each fixing the previous one's errors. Often the top performer on tabular data.
- **Stacking:** a meta-model learns to combine other models' predictions.

### 4.4 Clustering
- **k-Means:** assign points to k centroids and iterate.
- **Hierarchical clustering:** build a tree of clusters (dendrogram).
- **DBSCAN:** density-based; finds odd-shaped clusters and noise.
- **Gaussian Mixture Models:** soft, probabilistic clusters.

### 4.5 Dimensionality Reduction
- **PCA (Principal Component Analysis):** project onto directions of maximum variance.
- **t-SNE / UMAP:** 2D/3D visualization of high-dimensional data.

---

## 5. The ML Workflow

```
Problem → Data collection → Cleaning → Feature engineering → Split data
   → Train → Evaluate → Tune → Deploy → Monitor
```

1. **Define the problem:** classification or regression? What is the business metric?
2. **Collect data:** databases, logs, APIs, files.
3. **Clean data:** handle missing values, duplicates, outliers, wrong types.
4. **Explore (EDA):** distributions, correlations, class balance.
5. **Feature engineering:**
   - encode categories (one-hot, ordinal, target encoding)
   - scale numbers (standardization, min-max)
   - create new features (ratios, date parts, aggregations)
   - select useful features
6. **Split data:** train / validation / test (e.g. 70/15/15).
7. **Train** the model.
8. **Evaluate** with the right metrics.
9. **Tune hyperparameters** (grid search, random search, Bayesian optimization).
10. **Deploy** as an API or batch job.
11. **Monitor** for drift and retrain.

---

## 6. Evaluating Models

### Classification metrics
- **Accuracy:** % correct. Misleading on imbalanced data.
- **Precision:** of predicted positives, how many are right?
- **Recall (sensitivity):** of actual positives, how many did we find?
- **F1 score:** harmonic mean of precision and recall.
- **ROC-AUC:** ability to rank positives above negatives across thresholds.
- **Confusion matrix:** counts of TP, FP, TN, FN.

### Regression metrics
- **MAE:** mean absolute error.
- **MSE / RMSE:** penalizes big errors more.
- **R²:** proportion of variance explained.

### Clustering metrics
- **Silhouette score**, **Davies-Bouldin index**.

**Choosing a metric:** fraud detection cares about recall; spam filtering may care about precision; always match the metric to the business cost of errors.

---

## 7. Core Concepts

- **Overfitting:** model memorizes training data and performs poorly on new data (high variance).
- **Underfitting:** model too simple to capture the pattern (high bias).
- **Bias-variance tradeoff:** balance between too simple and too complex.
- **Regularization:** penalty on complexity (L1, L2) to reduce overfitting.
- **Cross-validation:** split data into k folds; train and validate k times for a more reliable estimate.
- **Data leakage:** information from the test set or the future leaks into training, giving falsely great results.
- **Hyperparameters:** settings chosen before training (e.g. tree depth, k in k-NN).
- **Parameters:** values learned during training (e.g. coefficients).
- **Class imbalance:** handle with resampling (SMOTE), class weights, or better metrics.
- **Curse of dimensionality:** too many features makes data sparse and models worse.
- **Feature scaling:** matters for k-NN, SVM, linear models; not for tree-based models.

---

## 8. Example: Scikit-learn in Python

```python
import pandas as pd
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

df = pd.read_csv("customers.csv")
X = df.drop(columns="churned")
y = df["churned"]

num_cols = ["age", "monthly_spend"]
cat_cols = ["plan", "region"]

preprocess = ColumnTransformer([
    ("num", StandardScaler(), num_cols),
    ("cat", OneHotEncoder(handle_unknown="ignore"), cat_cols),
])

model = Pipeline([
    ("prep", preprocess),
    ("clf", RandomForestClassifier(n_estimators=200, random_state=42)),
])

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

print("CV F1:", cross_val_score(model, X_train, y_train, cv=5, scoring="f1").mean())

model.fit(X_train, y_train)
print(classification_report(y_test, model.predict(X_test)))
```

Using a `Pipeline` keeps preprocessing and the model together and helps prevent data leakage.

---

## 9. Real-World Use Cases

| Domain | Task | Typical algorithm |
|---|---|---|
| Banking | Credit scoring, fraud detection | Logistic regression, gradient boosting |
| Retail | Demand forecasting, recommendations | Regression, k-NN, association rules |
| Marketing | Customer segmentation, churn prediction | k-Means, random forest |
| Healthcare | Risk prediction from patient records | Logistic regression, tree ensembles |
| Email | Spam filtering | Naive Bayes, SVM |
| Manufacturing | Predictive maintenance, anomaly detection | Isolation forest, XGBoost |
| Real estate | Price estimation | Linear regression, gradient boosting |

---

## 10. When to Choose Traditional ML

**Good fit:**
- Tabular/structured data
- Small or medium dataset
- Need explainability (finance, healthcare, regulation)
- Limited compute or budget
- Need fast training and low-latency predictions
- Want a strong baseline quickly

**Consider deep learning instead:**
- Images, audio, video, free text
- Very large datasets
- Complex patterns that hand-made features cannot capture

---

## 11. Tools and Libraries

| Purpose | Tools |
|---|---|
| Core ML | **scikit-learn** |
| Boosting | XGBoost, LightGBM, CatBoost |
| Data handling | pandas, NumPy |
| Visualization | matplotlib, seaborn, plotly |
| Notebooks | Jupyter, Google Colab |
| Experiment tracking | MLflow, Weights & Biases |
| Explainability | SHAP, LIME |
| Imbalanced data | imbalanced-learn |
| Deployment | Flask/FastAPI, Docker, cloud ML services |

---

## 12. Common Pitfalls

- Evaluating on the training data
- Data leakage (scaling or encoding before splitting)
- Using accuracy on imbalanced data
- Skipping a simple baseline model
- Over-tuning on the test set
- Ignoring data quality
- Not monitoring models after deployment (data drift)

---

## 13. MLOps Link (Ties Back to CI/CD)

Traditional ML models are shipped with pipelines too:
- version the **code**, **data** and **model**
- automated training and testing in CI
- model registry and deployment as an API
- monitoring for drift and scheduled retraining

This practice is called **MLOps**.

---

## 14. Cheat Sheet: Which Algorithm First?

| Situation | Try first |
|---|---|
| Predict a number, need interpretability | Linear / Ridge regression |
| Binary classification baseline | Logistic regression |
| Tabular data, best accuracy | XGBoost / LightGBM / Random forest |
| Text classification (simple) | Naive Bayes, logistic regression on TF-IDF |
| Group customers | k-Means |
| Find outliers | Isolation Forest |
| Reduce features / visualize | PCA, UMAP |
| Tiny dataset | k-NN, SVM, regularized linear models |

---

## 15. One-Paragraph Summary

Traditional machine learning uses classical algorithms such as linear and logistic regression, decision trees, random forests, SVMs, k-NN, k-Means and gradient boosting to learn patterns from data. It shines on structured tabular data, trains fast, needs less data and compute than deep learning, and is easier to explain. The work centers on cleaning data, engineering features, choosing the right metric, avoiding overfitting and leakage, and monitoring the model once it is deployed.

---

## 16. Revision Questions

1. What is the difference between supervised and unsupervised learning?
2. Give one example each of classification and regression.
3. Why is accuracy a poor metric for imbalanced data?
4. Explain overfitting and two ways to reduce it.
5. How does a random forest differ from gradient boosting?
6. What is data leakage? Give an example.
7. Why does feature scaling matter for k-NN but not for decision trees?
8. When would you choose traditional ML over deep learning?
9. What is cross-validation and why use it?
10. What is the bias-variance tradeoff?
