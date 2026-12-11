# econ5200-lab19-random-forests
# Tree-Based Models: Random Forests, XGBoost and SHAP

## Objective

I compared tree-based models on the California Housing data, corrected an evaluation error in an earlier comparison, and used SHAP values to see which features drove the best model's predictions.

## Methodology

- Reviewed an existing model comparison and found that the random forest had been scored on its own training rows, not the test rows. I re-scored it on the test rows and compared it with a single decision tree and Ridge regression.
- Explained why a feature-importance ranking cannot support a policy recommendation. Importance shows which features the model relies on for its predictions. It does not show what would happen to house values if a feature were changed.
- Compared impurity-based importance (MDI) with permutation importance.
- Tuned the random forest with cross-validation, then compared it with XGBoost on the test rows.
- Calculated SHAP values for the XGBoost model to see which features moved its predictions the most.
- Wrote my own prompt asking an AI for a function that summarises SHAP values. After one round, I checked the function's output against my own results and ran it through three checks.

## Key Findings

- **The original result was inflated.** The analyst reported a random forest R² of 0.9735, but that score came from the training rows. On the test rows the forest scored 0.8046. It still beat the single tree (0.6228) and Ridge (0.5759).
- **Feature importance is not a causal claim.** A ranking tells me what the model uses to predict. It does not tell me what to change in the real world. MDI and permutation importance can also rank features differently, so the method I choose affects the ranking I get.
- **XGBoost did best.** On the test rows, XGBoost reached R² 0.8339 and the tuned forest reached 0.8094, slightly better than the untuned forest's 0.8046.
- **Location mattered most.** In the XGBoost SHAP values, Latitude moved the predictions more than any other feature.
- **The AI-written function checked out.** All 16 numbers it produced matched mine, in the same order, and it passed all three check runs.
