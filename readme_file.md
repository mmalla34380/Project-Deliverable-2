#  Project Deliverable 2: Regression Modeling and Performance Evaluation

## Dataset Summary

**Dataset:** Heart Disease Prediction Dataset  
**Total Samples:** 303 entries  
**Features:** 14 columns (13 predictive features + 1 target variable)  
**Target Variable:** Binary (0 = no heart disease, 1 = heart disease)

### Original Features:
- **age**: Age in years (29-77)
- **sex**: Gender (1 = male, 0 = female)
- **cp**: Chest pain type (0-3)
- **trestbps**: Resting blood pressure (94-200 mm Hg)
- **chol**: Serum cholesterol (126-564 mg/dl)
- **fbs**: Fasting blood sugar > 120 mg/dl
- **restecg**: Resting ECG results (0-2)
- **thalach**: Maximum heart rate achieved (71-202)
- **exang**: Exercise induced angina
- **oldpeak**: ST depression induced by exercise
- **slope**: Slope of peak exercise ST segment (0-2)
- **ca**: Number of major vessels (0-4)
- **thal**: Thalassemia (0-3)
- **target**: Heart disease presence

## Modeling Process

### 1. Feature Engineering
Created 8 new features to enhance model performance:
- **age_group**: Categorized age into groups (≤40, 41-50, 51-60, 60+)
- **chol_category**: Cholesterol levels (Normal <200, Borderline 200-240, High >240)
- **bp_category**: Blood pressure levels (Normal <120, Elevated 120-140, High >140)
- **hr_reserve**: Heart rate reserve calculation
- **age_chol_interaction**: Age × Cholesterol interaction
- **age_thalach_interaction**: Age × Max heart rate interaction
- **risk_score**: Composite cardiovascular risk score
- **cardio_efficiency**: Cardiovascular efficiency (thalach/trestbps)

**Final Feature Count:** 22 features

### 2. Data Preparation
- Train-test split: 80-20 (242 training, 61 testing samples)
- Feature scaling: StandardScaler applied to all features
- No missing values in the dataset

### 3. Models Developed
Four regression models were built and evaluated:

1. **Linear Regression** - Baseline model
2. **Ridge Regression** - L2 regularization (alpha=1.0)
3. **Lasso Regression** - L1 regularization (alpha=0.01)
4. **Polynomial Regression** - Degree 2 polynomial features

### 4. Evaluation Metrics
- R² Score (coefficient of determination)
- RMSE (Root Mean Squared Error)
- MSE (Mean Squared Error)
- MAE (Mean Absolute Error)
- 5-Fold Cross-Validation

## Evaluation Results

### Model Performance Summary

| Model | Train R² | Test R² | Train RMSE | Test RMSE | CV R² (Mean) |
|-------|----------|---------|------------|-----------|--------------|
| Linear Regression | 0.5331 | 0.4585 | 0.3400 | 0.3675 | 0.4351 |
| Ridge Regression | 0.5311 | 0.4903 | 0.3407 | 0.3565 | 0.4392 |
| **Lasso Regression** | **0.5067** | **0.5363** | **0.3494** | **0.3401** | **0.4285** |
| Polynomial Regression | 0.9527 | -7.0222 | 0.1082 | 1.4145 | -38.1808 |

### Best Model: Lasso Regression
- **Test R² Score:** 0.5363 (explains 53.63% of variance)
- **Test RMSE:** 0.3401
- **Lowest overfitting:** Train-Test R² gap of only 0.0295
- **Stable cross-validation:** Mean CV R² of 0.4285

## Key Insights

### 1. Model Performance
- **Lasso Regression outperformed all other models** with the highest test R² score (0.5363)
- Ridge and Linear Regression showed similar performance (~0.49 and ~0.46 test R²)
- Polynomial Regression severely overfitted (train R² = 0.95, test R² = -7.02)

### 2. Regularization Benefits
- Lasso's L1 regularization helped with feature selection and reduced overfitting
- Ridge also performed well with minimal overfitting
- Regularization was essential for model generalization

### 3. Top 5 Most Important Features
Based on Linear Regression coefficients:
1. **age_thalach_interaction** (-0.4760) - Strong negative impact
2. **hr_reserve** (0.3529) - Positive predictor
3. **thalach** (0.2314) - Max heart rate contributes positively
4. **cardio_efficiency** (-0.2261) - Negative relationship
5. **age** (0.2250) - Age increases risk

### 4. Feature Engineering Impact
- Engineered features (interactions and composite scores) were among the most important predictors
- Creating domain-specific features improved model interpretability
- Feature scaling was crucial for regularization methods

### 5. Cross-Validation Results
- All linear models showed consistent CV scores (0.43-0.44)
- Low standard deviation indicates stable performance across folds
- Polynomial model's negative CV score confirmed severe overfitting

## Challenges and Solutions

### Challenge 1: Binary Target Variable
**Problem:** The target is binary (0/1) but we used regression models for this deliverable.  
**Solution:** Treated predictions as probabilities and evaluated using regression metrics. Acknowledged that classification models would be more appropriate for this problem.

### Challenge 2: Feature Binning Errors
**Problem:** Initial bin ranges didn't cover all data values, causing NaN errors.  
**Solution:** Dynamically calculated min/max values for each feature and adjusted bin ranges to include all data points.

### Challenge 3: Polynomial Overfitting
**Problem:** Polynomial regression showed extreme overfitting (95% train R², -700% test R²).  
**Solution:** 
- Kept degree=2 to demonstrate the concept
- Used regularization in Ridge/Lasso to control complexity
- Documented the overfitting as a learning point

### Challenge 4: Feature Scaling
**Problem:** Features had vastly different scales (age: 29-77, cholesterol: 126-564).  
**Solution:** Applied StandardScaler to normalize all features before modeling, which is essential for regularization methods.

### Challenge 5: Model Selection
**Problem:** Determining which model truly generalizes best.  
**Solution:** Used 5-fold cross-validation to validate performance and selected the model with the best test R² and lowest train-test gap (Lasso).

## Conclusions

1. **Lasso Regression is the best model** for this dataset with a test R² of 0.5363
2. **Feature engineering significantly contributed** to model performance
3. **Regularization is essential** to prevent overfitting (as seen with polynomial regression)
4. **Cross-validation confirmed** that the models generalize reasonably well
5. The moderate R² scores suggest that **heart disease prediction is complex** and may benefit from classification approaches
