# Machine Learning Fundamentals Quick Reference

## 1. Machine Learning Fundamentals

### 1. What is Machine Learning?
Machine Learning (ML) is a branch of AI that enables systems to learn patterns from data and make predictions or decisions without explicitly programming every rule.

**Example:** Predicting house prices based on area, location, and number of rooms.

### 2. AI vs. Machine Learning vs. Deep Learning
* **AI:** Broad field of building systems capable of performing tasks that require human-like intelligence.
* **ML:** Subset of AI where algorithms learn patterns directly from data.
* **Deep Learning:** Subset of ML that uses multi-layer artificial neural networks to learn hierarchical representations.

### 3. Types of Machine Learning
1. **Supervised Learning:** Learns from labeled input-output pairs.
2. **Unsupervised Learning:** Discovers hidden patterns or groupings in unlabeled data.
3. **Semi-supervised Learning:** Combines a small set of labeled data with a large pool of unlabeled data.
4. **Reinforcement Learning:** Trains an agent to make sequential decisions via rewards and penalties.

### 4. Supervised Learning
Trains a model on labeled data where both input features ($X$) and ground-truth outputs ($y$) are known.

**Example:** Classifying emails as Spam or Not Spam using historical labeled emails.

### 5. Unsupervised Learning
Finds inherent structure, clusters, or lower-dimensional representations in unlabeled data.

**Example:** Segmenting customers by purchasing behavior using K-Means clustering.

### 6. Reinforcement Learning
An agent interacts with an environment, takes actions, and learns a policy that maximizes cumulative reward.

**Example:** Training a robot to navigate an obstacle course by rewarding goal completion.

### 7. Classification vs. Regression
* **Classification:** Predicts discrete categories or class labels (e.g., churn vs. retain).
* **Regression:** Predicts continuous numerical values (e.g., annual customer spend).

### 8. Features and Labels
* **Features ($X$):** Input variables used to make predictions (e.g., area, bedrooms, neighborhood).
* **Label / Target ($y$):** The outcome variable the model predicts (e.g., house price).

### 9. Dataset Structure
A tabular dataset consists of rows (observations/samples) and columns (features and target variable) used to train, validate, and test models.

### 10. Training, Validation, and Test Sets
* **Training Set:** Fits model parameters.
* **Validation Set:** Tunes hyperparameters and guides model selection.
* **Test Set:** Evaluates final generalization performance on completely unseen data (touched only once at the end).

A common split is 70% training, 15% validation, and 15% testing, depending on dataset size.

---

## 2. Data Preprocessing and Feature Engineering

### 11. Data Preprocessing
Cleaning and transforming raw data into a format suitable for modeling, including handling missing values, deduplication, encoding categorical variables, and feature scaling.

### 12. Handling Missing Values
* **Mean Imputation:** Replaces missing numerical values with the feature mean (sensitive to outliers).
* **Median Imputation:** Replaces missing numerical values with the median (robust to outliers).
* **Mode Imputation:** Replaces missing categorical values with the most frequent category.
* **Indicator + Imputation / Deletion:** Adds a binary missingness flag or drops rows/columns when missingness is small or unrecoverable.

**Example:** For ages `[20, 25, 30, NULL]`, mean imputation replaces `NULL` with `25`.

### 13. Outliers
Observations that deviate markedly from the rest of the distribution and can distort linear models and distance-based algorithms. Common detection methods include the Interquartile Range ($IQR = Q_3 - Q_1$) rule and Z-scores ($|Z| > 3$).

### 14. Feature Scaling
Rescales numerical features so large-magnitude features do not dominate distance calculations (KNN, K-Means, SVM) or gradient descent convergence. Tree-based models (Decision Trees, Random Forests, XGBoost) do not require scaling.

### 15. Normalization vs. Standardization
* **Normalization (Min-Max Scaling):** Rescales values to a fixed range, typically $[0, 1]$:
$$X_{\text{norm}} = \frac{X - X_{\min}}{X_{\max} - X_{\min}}$$
* **Standardization (Z-score Scaling):** Centers data to mean $\mu = 0$ and standard deviation $\sigma = 1$:
$$Z = \frac{X - \mu}{\sigma}$$

### 16. Categorical Encoding
Converts categorical text variables into numerical inputs:
* **One-Hot Encoding:** Creates binary indicator columns for each category (ideal for nominal data with low cardinality).
* **Ordinal Encoding:** Maps ordered categories to integers (e.g., `Low = 0`, `Medium = 1`, `High = 2`).
* **Target / Frequency Encoding:** Encodes high-cardinality categories using target statistics (must be computed strictly inside training folds to prevent leakage).

### 17. Feature Engineering
Creating informative features from domain knowledge or raw attributes—such as deriving `age` from `date_of_birth`, extracting cyclical time features, or creating interaction terms.

### 18. Feature Selection
Selecting the most predictive subset of features via filter methods (correlation, mutual information), wrapper methods (RFE), or embedded methods (Lasso $L_1$, tree feature importance) to reduce noise and training cost.

### 19. Data Leakage
Occurs when information unavailable at prediction time leaks into training (e.g., fitting a scaler on the full dataset before splitting, or using post-outcome attributes). Leakage inflates validation scores while causing failure in production.

### 20. Parameters vs. Hyperparameters
* **Parameters:** Internal values learned automatically from data during training (e.g., linear regression weights, neural network weights).
* **Hyperparameters:** External configuration settings chosen prior to training (e.g., learning rate, tree depth, $k$ in KNN, regularization strength $\lambda$).

---

## 3. Model Training and Generalization

### 21. Overfitting
Occurs when a model memorizes training data and noise rather than learning generalizable patterns, resulting in low training error but high validation/test error.

### 22. Underfitting
Occurs when a model lacks sufficient capacity or features to capture the underlying signal, resulting in high error on both training and test sets.

### 23. Preventing Overfitting
* Gather more diverse training data or apply data augmentation.
* Apply regularization ($L_1$, $L_2$, dropout).
* Reduce model complexity (limit tree depth, prune branches, reduce features).
* Use cross-validation and early stopping.

### 24. Bias-Variance Trade-off
Total expected generalization error decomposes into irreducible noise plus squared bias and variance:
$$\text{Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Noise}$$
* **High Bias:** Overly rigid model that underfits.
* **High Variance:** Overly flexible model sensitive to small fluctuations in training data that overfits.

### 25. Cross-Validation
Evaluates generalization across multiple data splits. In **$K$-Fold Cross-Validation**, data is split into $K$ equal folds; the model trains on $K-1$ folds and validates on the remaining fold, repeating $K$ times and averaging the score. Use **Stratified $K$-Fold** for imbalanced classification.

### 26. Gradient Descent
An iterative optimization algorithm that updates parameters $\theta$ opposite to the gradient of the loss function $J(\theta)$:
$$\theta := \theta - \eta \nabla_{\theta} J(\theta)$$
Variants include Batch Gradient Descent, Stochastic Gradient Descent (SGD), and Mini-Batch Gradient Descent.

### 27. Learning Rate ($\eta$)
Controls the step size during gradient descent updates:
* **Too high:** Overshoots minima and diverges.
* **Too low:** Converges very slowly and risks getting stuck in poor local minima or plateaus.

### 28. Loss Functions
Quantifies the discrepancy between predicted values $\hat{y}$ and true targets $y$:
* **Regression:** Mean Squared Error ($\text{MSE} = \frac{1}{n}\sum (y_i - \hat{y}_i)^2$), Mean Absolute Error ($\text{MAE}$), Huber Loss.
* **Classification:** Binary Cross-Entropy (Log Loss) and Categorical Cross-Entropy.

### 29. Regularization ($L_1$ and $L_2$)
Adds a penalty term to the loss function to constrain parameter magnitudes:
* **$L_1$ (Lasso):** Adds $\lambda \sum |\theta_j|$, driving weak feature weights to exact zero (sparse feature selection).
* **$L_2$ (Ridge):** Adds $\lambda \sum \theta_j^2$, shrinking weights smoothly toward zero and handling collinearity.
* **Elastic Net:** Combines both $L_1$ and $L_2$ penalties.

### 30. Epoch, Batch, and Iteration
* **Epoch:** One complete pass through the entire training dataset.
* **Batch:** A subset of samples processed together before a weight update.
* **Iteration:** A single parameter update step. With $1,000$ samples and batch size $100$, $1\text{ epoch} = 10\text{ iterations}$.

---

## 4. Important Machine Learning Algorithms

### 31. Linear Regression
Models a continuous target as a linear combination of inputs:
$$\hat{y} = w_1 x_1 + w_2 x_2 + \dots + w_n x_n + b$$
Assumes linearity, independence of errors, homoscedasticity, and low multicollinearity.

### 32. Logistic Regression
Models class probabilities for binary classification by passing a linear score $z = w^T x + b$ through the sigmoid function:
$$\sigma(z) = \frac{1}{1 + e^{-z}} \in (0, 1)$$

### 33. Linear Regression vs. Logistic Regression

| Aspect | Linear Regression | Logistic Regression |
| :--- | :--- | :--- |
| **Task** | Regression | Classification |
| **Output** | Unbounded continuous value $(-\infty, \infty)$ | Probability in $(0, 1)$ via sigmoid |
| **Loss Function** | Mean Squared Error (MSE) | Binary Cross-Entropy (Log Loss) |
| **Example** | House price prediction | Email spam classification |

### 34. Decision Trees
Splits data recursively into axis-aligned regions using impurity metrics such as **Gini Impurity** or **Entropy (Information Gain)** for classification, and **Variance / MSE reduction** for regression. Easy to interpret, but prone to overfitting unless pruned or depth-limited.

### 35. Ensemble Learning: Bagging vs. Boosting
* **Bagging (e.g., Random Forest):** Trains many independent trees on bootstrap samples with random feature subsets and aggregates predictions (majority vote or average), primarily reducing **variance**.
* **Boosting (e.g., Gradient Boosting, XGBoost, LightGBM):** Trains weak learners sequentially, where each tree corrects the residual errors of prior trees, primarily reducing **bias**.

### 36. K-Nearest Neighbors (KNN)
A non-parametric, instance-based algorithm that predicts based on the $k$ closest training points using a distance metric (e.g., Euclidean or Manhattan distance). Requires feature scaling and slows down at inference on large datasets.

### 37. Support Vector Machine (SVM)
Finds the hyperplane that maximizes the geometric margin between classes, relying only on boundary points (**support vectors**). Uses the **kernel trick** (e.g., RBF, polynomial) to separate non-linear data in higher-dimensional spaces.

### 38. Naive Bayes
A fast probabilistic classifier applying Bayes' theorem under the conditional independence assumption among features given the class:
$$P(y \mid X) \propto P(y) \prod_{i=1}^{n} P(x_i \mid y)$$
Works particularly well for high-dimensional text classification (e.g., spam filtering).

### 39. K-Means Clustering
Partitions unlabeled data into $k$ clusters by minimizing within-cluster variance:
1. Initialize $k$ centroids (e.g., via K-Means++).
2. Assign each point to its nearest centroid.
3. Recompute each centroid as the mean of assigned points.
4. Repeat until assignments converge.

### 40. Principal Component Analysis (PCA)
An unsupervised linear dimensionality reduction technique that projects correlated features onto orthogonal axes (**principal components**) ordered by maximum explained variance. Always standardize features before applying PCA.

---

## 5. Model Evaluation and Performance Metrics

### 41. Confusion Matrix
Summarizes classification outcomes across four counts:
* **True Positive (TP):** Actual positive predicted as positive.
* **True Negative (TN):** Actual negative predicted as negative.
* **False Positive (FP):** Actual negative predicted as positive (Type I error).
* **False Negative (FN):** Actual positive predicted as negative (Type II error).

### 42. Accuracy
Proportion of total predictions that are correct:
$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
Misleading on heavily imbalanced datasets.

### 43. Precision
Proportion of positive predictions that are truly positive:
$$\text{Precision} = \frac{TP}{TP + FP}$$
Prioritize when false positives are costly (e.g., flagging legitimate emails as spam).

### 44. Recall (Sensitivity / True Positive Rate)
Proportion of actual positives correctly identified by the model:
$$\text{Recall} = \frac{TP}{TP + FN}$$
Prioritize when false negatives are costly (e.g., missing a malignant tumor or fraudulent transaction).

### 45. F1-Score
The harmonic mean of precision and recall, penalizing extreme imbalance between the two:
$$F_1 = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

### 46. ROC-AUC vs. PR-AUC
* **ROC-AUC:** Area under the curve plotting True Positive Rate vs. False Positive Rate across all thresholds ($1.0$ = perfect separation, $0.5$ = random guessing).
* **PR-AUC:** Area under the Precision-Recall curve; more informative than ROC-AUC when the positive class is very rare.

### 47. Regression Metrics: MAE, MSE, RMSE, and $R^2$
* **MAE:** $\frac{1}{n}\sum |y_i - \hat{y}_i|$ — robust to outliers; in target units.
* **MSE:** $\frac{1}{n}\sum (y_i - \hat{y}_i)^2$ — penalizes large errors heavily.
* **RMSE:** $\sqrt{\text{MSE}}$ — penalizes large errors while preserving original target units.
* **$R^2$ (Coefficient of Determination):** Proportion of target variance explained by the model:
$$R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$$

### 48. Handling Imbalanced Datasets
When one class dominates (e.g., 99% legitimate vs. 1% fraud):
* Use **Stratified K-Fold** splitting so every fold preserves class proportions.
* Apply **class weights** (`class_weight='balanced'`) to penalize minority errors more strongly.
* Resample **only the training folds** using oversampling, undersampling, or **SMOTE** (never resample validation/test data).
* Tune the classification probability threshold and evaluate with **Precision, Recall, F1, and PR-AUC**.