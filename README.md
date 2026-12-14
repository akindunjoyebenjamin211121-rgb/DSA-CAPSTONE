# DSA-CAPSTONE
Financial Stress
Can you use mobile money transactions to spot early signs of financial hardship?
Mobile money is central to everyday financial life across Africa. It helps millions of households and small businesses receive income, send money, pay bills, access services, and manage day-to-day expenses.
But when financial pressure begins to build, customers often show early warning signs in their transaction behaviour before any formal default occurs. Detecting these signals early can help financial institutions provide timely support and reduce the risk of deeper financial hardship.
Your task is to build a machine learning model that predicts which customers are likely to experience financial stress in the next 30 days, using six months of mobile money transaction history.
Evaluation
The challenge uses multi-metric evaluation. Your predictions will be evaluated against two error metrics: Log Loss and ROC-AUC. The final leaderboard score is the weighted average of the two metrics:
Log Loss (60%): measures how well predicted probabilities match actual outcomes and penalises confident incorrect predictions.
ROC-AUC (40%): measures how well the model ranks stressed customers above non-stressed customers



Climatic Risk
Summary of Findings, Conclusions & Recommendations
Key Findings
Data Patterns: The training dataset contains 3,146 observations with no missing values or duplicate rows. The target variable (is_climate_sensitive) is moderately imbalanced, with 65.1% climate-sensitive cases (2,047) and 34.9% non-sensitive cases (1,099). Rural zones showed higher climate sensitivity than peri-urban zones. Additionally, the age distribution is heavily skewed toward young children (median age of 3.0 years).
Model Comparison: We evaluated Logistic Regression (baseline), Random Forest, and Gradient Boosting. The tuned Random Forest achieved an F1 score of 0.81 and ROC-AUC of 0.81, while the Gradient Boosting model achieved the highest baseline F1 score of 0.83 and ROC-AUC of 0.84, outperforming the baseline Logistic Regression model's F1 score of 0.82 and ROC-AUC of 0.82.
Key Drivers: Permutation importance revealed that age, death_year, and gender were the strongest predictors of climate sensitivity in this model.
Decisions & Justifications
Preprocessing: A scikit-learn Pipeline with ColumnTransformer was used to scale numeric features and one-hot encode categoricals (zone, gender, location) after a stratified 80/20 train-validation split to prevent data leakage.
Metric Selection: F1 Score and ROC-AUC were prioritized alongside Accuracy because of the class imbalance, ensuring both precision and recall were properly evaluated.
Recommendations
Targeted Monitoring: Focus climate-health early warning systems on the highest-risk age groups (especially infants and young children under 3 years) and in Rural zones, which represent the majority of climate-sensitive cases.
Data Collection: Improve data completeness for features and collect finer-grained environmental variables, such as humidity or daily temperature fluctuations, to enhance prediction accuracy.
Next Steps: Periodically retrain the model as new seasonal and multi-year data arrives to account for shifting long-term climate patterns.
