## Diabetes Prediction

Predicts whether a patient is likely to have diabetes using a **Decision Tree Classifier** trained on the Pima-style diabetes dataset.

### What’s in this repo

- **`DiabetesPrediction-DecisionTree.ipynb`**: end-to-end workflow (load data → train/test split → baseline model → hyperparameter tuning with GridSearchCV → evaluation).
- **`Diabetes.csv`**: dataset.

### Dataset

Target column:
- **`Outcome`**: `0` (non-diabetic) / `1` (diabetic)

Features:
- **`Pregnancies`**
- **`Glucose`**
- **`BloodPressure`**
- **`SkinThickness`**
- **`Insulin`**
- **`BMI`**
- **`DiabetesPedigreeFunction`**
- **`Age`**

### Model

The notebook trains:
- **Baseline**: `DecisionTreeClassifier`
- **Tuned model**: `GridSearchCV` over `max_depth`, `min_samples_split`, `min_samples_leaf` (5-fold CV)

### Example results

On a 90/10 stratified split:
- **Baseline Decision Tree**: accuracy ≈ **0.740**
- **Tuned Decision Tree**: accuracy ≈ **0.779**

Metrics can vary slightly depending on environment and library versions.

### License

No license is included yet.
