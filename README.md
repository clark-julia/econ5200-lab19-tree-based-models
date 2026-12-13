# econ5200-lab19-tree-based-models
# Tree-Based Models: Random Forests, XGBoost and SHAP

## Objective
I used tree-based machine learning models to predict California housing values, compare model performance, evaluate feature importance, and interpret predictions using SHAP values.

## Methodology
- Identified and corrected an error in the original model comparison where the random forest was evaluated on training data instead of testing data.
- Compared a single decision tree, Ridge regression, and a random forest using test-set R².
- Examined why feature importance does not establish causation or justify policy recommendations.
- Compared Mean Decrease in Impurity (MDI) with permutation importance to understand how different methods rank predictive features.
- Tuned the random forest using cross-validation and compared its performance against XGBoost on the test data.
- Used SHAP values to measure how individual features influence XGBoost predictions and examined their direction of influence.
- Developed a prompt for AI to create a reusable SHAP summary function and tested its accuracy against my original results.

## Key Findings
- The original random forest R² of 0.9735 was misleading because it was calculated using training data. After correcting the comparison, its test R² was 0.8046, compared with 0.6228 for the single decision tree and 0.5759 for Ridge regression.
- Feature importance rankings varied between MDI and permutation importance. AveOccup ranked higher with MDI, while Latitude and Longitude ranked higher with permutation importance. Neither method establishes a causal relationship.
- XGBoost achieved the best test performance, with an R² of 0.8339 compared with 0.8094 for the tuned random forest.
- Latitude had the greatest average absolute SHAP value (0.5241), making it the most influential feature in XGBoost's predictions.
- The AI-generated SHAP function passed all three validation tests in the first round. All 16 numerical comparisons matched my original calculations, including tests with different models and renamed features.
