📘 Sales Prediction Report


1. Problem Statement

The goal is to predict product sales based on advertising expenditures across TV, Radio, and Newspaper channels.

Why important?
Businesses spend heavily on advertising, and knowing which channel drives sales helps optimize budgets and improve ROI.

Type of Problem: Regression (continuous output → Sales).



2. Dataset Summary

Rows: 200
Features: TV, Radio, Newspaper
Target: Sales
Data Quality: No missing values, clean dataset.



3. Exploratory Data Analysis (Key Findings)

1]TV and Radio show strong positive correlation with Sales.
2]Newspaper shows weak/insignificant correlation with Sales.
3]Sales increase almost linearly with TV + Radio spend.



4. Models EvaluatedLinear Regression (Baseline Model)
MAE: 1.27
RMSE: 1.71
R²: 0.906

➡️ Explains about 90.6% of variance in sales.
➡️ Simple and interpretable, but may miss non-linear patterns.

🔹 Random Forest Regressor (Advanced Model)

R²: 0.953

➡️ Explains about 95.3% of variance in sales.
➡️ More accurate, captures non-linear interactions.

5. Feature Importance (Random Forest)
Feature	Importance
TV	0.845 ✅
Radio	0.137
Newspaper	0.018 ❌

➡️ TV dominates sales impact, Radio contributes moderately, Newspaper adds very little value.

6. Comparison of Algorithms
Model	            MAE ↓	 RMSE ↓	   R² ↑
Linear Regression	1.27	 1.71	   0.906
Random Forest	     —	      —	       0.953

(MAE/RMSE for Random Forest weren’t printed in your run, but R² shows clear superiority)

7. Business Insights

1]TV is the strongest driver of sales → majority of budget should go here.
2]Radio helps, but at a smaller scale.
3]Newspaper contributes almost nothing → budget can be reduced.
4]Switching from Linear to Random Forest improves accuracy by ~5%.

8. Conclusion

Best Algorithm: Random Forest (R² ≈ 95.3%).
Baseline Model: Linear Regression (R² ≈ 90.6%).
Recommendation: Focus on TV + Radio ads, cut Newspaper spend.

