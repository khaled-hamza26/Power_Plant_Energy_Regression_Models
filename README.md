# Power Plant Energy Prediction

Machine Learning regression project for predicting power plant energy output using environmental factors.

## Dataset Features
- AT → Atmospheric Temperature
- V → Exhaust Vacuum
- AP → Ambient Pressure
- RH → Relative Humidity
- PE → Power Output

## Regression Models Used
1. Multiple Linear Regression
2. Polynomial Regression
3. Support Vector Regression (SVR)
4. Decision Tree Regression
5. Random Forest Regression

## Model Evaluation (R² Score)

| Model | R² Score |
|-------|----------|
| Multiple Linear Regression | 0.9325 |
| Polynomial Regression | 0.9455 |
| Support Vector Regression | 0.9481 |
| Decision Tree Regression | 0.9229 |
| Random Forest Regression | 0.9616 |

## Best Performing Model
Random Forest Regression achieved the highest accuracy with an R² Score of 0.9616.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Project Goal
Compare multiple machine learning regression algorithms to determine the best model for predicting power plant energy output.

## Workflow
1. Data Loading
2. Data Preprocessing
3. Model Training
4. Model Evaluation
5. Performance Comparison