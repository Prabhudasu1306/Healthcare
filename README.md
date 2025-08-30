🏥 Healthcare Dataset Preprocessing

This project uses the Healthcare Dataset from Kaggle. The dataset contains patient information such as demographics, medical condition, admission details, billing amount, medications, insurance providers, and test results.

📌 Steps in Data Preprocessing
1. Data Loading & Inspection

The dataset was loaded and inspected for structure, data types, and missing values.

2. Cleaning Column Names

Column names were standardized by removing unnecessary spaces and ensuring a consistent naming style.

3. Removing Unnecessary Columns

Non-predictive columns such as patient names, doctor names, hospital names, room numbers, and raw admission/discharge dates were dropped.

4. Handling Missing Values & Duplicates

Duplicate records were removed.

Missing values were either dropped or imputed where necessary.

5. Feature Engineering from Dates

A new feature Stay Duration was created from the difference between admission date and discharge date.

6. Encoding Categorical Features

Gender → Label Encoding

Blood Type → One-Hot Encoding

Medical Condition → One-Hot Encoding

Admission Type → Ordinal Encoding (Elective < Urgent < Emergency)

Test Results → Ordinal Encoding (Abnormal < Inconclusive < Normal)

Medication → One-Hot Encoding

Insurance Provider → One-Hot Encoding

7. Age Discretization

The continuous Age variable was converted into categories such as Very Young, Young, Middle Age, Senior, Elder.

8. Normalization & Standardization

The Billing Amount column was normalized to scale values between 0 and 1.

Standardization was considered where distribution needed mean-centered scaling.

9. Final Cleanup

Intermediate or redundant columns (original age, billing amount, etc.) were dropped to retain only the transformed features.

✅ Final Dataset

Cleaned and consistent

Encoded categorical variables

Age discretized

Billing amount normalized

Dataset ready for training machine learning classification models