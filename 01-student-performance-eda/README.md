# Student Performance Exploratory Data Analysis (EDA)

Exploratory Data Analysis on `StudentsPerformance.csv` (1,000 records, 8 original features) using Python (`pandas`, `matplotlib`, `seaborn`) to examine score distributions, pass rates, and demographic differences.

## Dataset Overview
- **Records:** 1,000 students (0 missing values, 0 duplicate rows)
- **Scores:** `math_score`, `reading_score`, `writing_score` (0–100)
- **Demographic & Context Features:** `gender`, `race` (`race/ethnicity`), `parental_education`, `lunch`, `test_course`

## Workflow
1. Data loading and schema inspection (`read_csv`, `info`, `isnull`, `duplicated`, `nunique`)
2. Column standardization (`rename`) and pass/fail feature engineering (threshold = 50)
3. Descriptive statistics (`describe`, `mean`, `std`, quartiles) and full-score counts (`== 100`)
4. Visualizations (`histplot`, `countplot`, `pie`, `boxplot`)

## Key Findings
- **Reading** has the highest mean (`69.17`) and pass rate (`910/1,000`), followed by **writing** (`68.05`, `886/1,000`), then **math** (`66.09`, `865/1,000`).
- **Gender patterns:** Males show higher medians in math, while females score higher in reading and writing, with low-score outliers present across groups.
- **Parental education:** Higher parental education levels generally align with higher score medians, though low outliers still appear.