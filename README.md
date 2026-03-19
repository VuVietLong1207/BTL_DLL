# HR Analytics Data Mining Project

This project analyzes employee performance and attrition (resignation) using data mining techniques. It follows a modular, reproducible pipeline as required.

## Project Objective
- **Knowledge Mining**: Identify patterns and association rules leading to resignation.
- **Clustering**: Group employees into meaningful profiles.
- **Classification**: Predict employee attrition with XGBoost and Random Forest.
- **Semi-supervised Learning**: Evaluate model performance when labels are scarce (10-30%).

## Directory Structure
```
DATA_MINING_PROJECT/
├── README.md               # Instructions
├── requirements.txt        # Dependencies
├── configs/
│   └── params.yaml         # Parameters and paths
├── data/
│   ├── raw/                # Original HR_Analytics.csv
│   └── processed/          # Cleaned/Encoded datasets
├── notebooks/              # Pipelines in 01-05 order
├── src/                    # Modular source code
└── scripts/                # Execution scripts
```

## How to Run
1.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
2.  **Execute the Pipeline**:
    - Run the entire modular pipeline:
      ```bash
      python scripts/run_pipeline.py
      ```
    - Run and generate reports from all notebooks:
      ```bash
      python scripts/run_papermill.py
      ```
3.  **View Results**:
    - Check `outputs/reports/` for CSV results and executed notebooks.
    - Check `outputs/figures/` for saved visualizations.

## Key Findings
- **Burnout Risk**: Employees with high evaluation scores and high monthly hours are at high risk if they haven't been promoted.
- **Satisfaction**: Satisfaction level stays the most critical predictor of attrition.
- **Semi-supervised**: Self-training shows improved PR-AUC when labeled data is limited to 5-10%.
