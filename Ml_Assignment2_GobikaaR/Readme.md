# Cardiovascular Disease Classification Assignment

## Problem statement
Predict whether a patient has cardiovascular disease (`target`: `0` = absence, `1` = presence) using clinical attributes from the Cardiovascular Disease Dataset[cite: 2, 7].

## Dataset description
- **Source & Selection Reason:** `Cardiovascular_Disease_Dataset.csv` selected because it has `1,000` rows and `12` clinical features after removing `patientid` and `target`[cite: 1, 2].
- **Target Variable:** `target` (`0` = No heart disease: 420 rows; `1` = Heart disease present: 580 rows; class distribution examined and preserved with stratified splitting)[cite: 2].
- **Feature Types:** Numeric (`age`, `restingBP`, `serumcholestrol`, `maxheartrate`, `oldpeak`, `noofmajorvessels`) and categorical/binary (`gender`, `chestpain`, `fastingbloodsugar`, `restingrelectro`, `exerciseangia`, `slope`)[cite: 2].
- **Preprocessing & Split:** Dropped `patientid` and duplicates, treated `0` values in `serumcholestrol` as missing, split `80:20` stratified with `random_state=42`, and fitted imputation, scaling, and encoding only on the training set[cite: 1, 2, 7].

## Github Repository Link
Paste your GitHub repository URL here after uploading[cite: 7].

## Models used
| ML Model Name | Accuracy | AUC | Precision | Recall | F1 | MCC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | 0.9750 | 0.9979 | 0.9744 | 0.9828 | 0.9785 | 0.9487 |
| Decision Tree | 0.9650 | 0.9633 | 0.9658 | 0.9741 | 0.9700 | 0.9281 |
| kNN | 0.9450 | 0.9787 | 0.9487 | 0.9569 | 0.9528 | 0.8870 |
| Naive Bayes | 0.9550 | 0.9945 | 0.9573 | 0.9655 | 0.9614 | 0.9075 |
| Random Forest | 0.9800 | 0.9995 | 0.9746 | 0.9914 | 0.9829 | 0.9590 |

![Classification Models Comparison](metrics_comparison.png)

## Model observations & Overall Winner
| ML Model Name | Observation about model performance |
| :--- | :--- |
| Logistic Regression | Strong, balanced scores (0.9750 accuracy, 0.9979 AUC, 0.9487 MCC) across standardized and encoded features[cite: 6]. |
| Decision Tree | Solid accuracy (0.9650) and F1 (0.9700), with slightly lower AUC (0.9633) and MCC (0.9281)[cite: 6]. |
| kNN | Good accuracy (0.9450) and AUC (0.9787), with the lowest MCC (0.8870) among the five models[cite: 6]. |
| Naive Bayes | High AUC (0.9945) and recall (0.9655) with 0.9550 accuracy and 0.9075 MCC[cite: 6]. |
| Random Forest | Best across all six metrics (0.9800 accuracy, 0.9995 AUC, 0.9746 precision, 0.9914 recall, 0.9829 F1, 0.9590 MCC)[cite: 6]. |
| Overall Winner | **Random Forest** is the overall winner because it achieves the highest score on every evaluation metric[cite: 6]. |