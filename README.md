# DSA-CAPSTONE
PROJECT
Summary of the Project & Results
1. Objective
The goal of this project was to identify early warning signs of financial hardship by analyzing 6 months of historical mobile money transaction behaviors and predicting which customers are likely to experience liquidity stress in the next 30 days.

2. Workflow Overview
Exploratory Data Analysis (EDA): Analyzed the distribution of customer age, transaction rates, regional trends, and class imbalances. The target variable liquidity_stress_next_30d was heavily imbalanced (~15% stress cases).
Feature Engineering: Developed high-impact behavioral indicators representing cash-out pressure and balance depletion over the 6-month timeline:
bal_change_m1_m6: Decline/growth trend of balances.
bal_m1_to_mean_ratio: Recent balance compared to historical averages.
m1_withdraw_to_bal: Ratio of current-month withdrawals to balance.
Data Preprocessing: Managed missing values across both train and test partitions (imputing missing values with 0) and performed One-Hot Encoding on categorical columns (gender, region, smartphone, segment, earning_pattern).
Model Development: Trained and evaluated 4 classifiers using a stratified 80/20 train/validation split. We utilized a weighted competition loss function (60% Log Loss + 40% (1 - ROC-AUC)).
3. Model Comparison & Metrics
Model	Accuracy	Precision	Recall	F1 Score	ROC-AUC	Log Loss	Combined Loss (Lower is Better)
Gradient Boosting	0.870300	0.731343	0.182156	0.291667	0.812982	0.326935	0.270968
Random Forest	0.857221	0.888889	0.029740	0.057554	0.786863	0.357099	0.299514
Logistic Regression	0.849046	0.433333	0.096654	0.158055	0.740852	0.385424	0.334914
Decision Tree	0.834332	0.389937	0.230483	0.289720	0.668593	0.721951	0.565734
4. Key Insights & Findings
Top Predictor: Feature importance rankings confirmed that the historical monthly daily average balances (m2_daily_avg_bal and m3_daily_avg_bal) along with the overall balance trend (bal_change_m1_m6) are the most powerful indicators of future liquidity stress.
Winning Model: Gradient Boosting yielded the best predictive performance, offering a strong balance between accurate rankings (ROC-AUC: 0.813) and well-calibrated probability predictions (Log Loss: 0.327).
5. Final Deliverable
The final test set predictions were generated using the optimized Gradient Boosting model and safely exported to liquidity_stress_predictions.csv containing estimated probabilities of financial stress for each test customer ID.
