# Cancer Risk Factors Classifier

A machine learning model that predicts cancer risk levels (High, Medium, Low) based on lifestyle and health factors using XGBoost.

## Overview

This project uses an XGBoost classifier to predict cancer risk levels based on 17 health and lifestyle features. The model achieves **87% accuracy** on the test set.

## Dataset

- **Source**: `cancer-risk-factors.csv`
- **Samples**: 497 records
- **Target**: Risk_Level (High, Medium, Low)
- **Class Distribution**:
  - Low: 214 (43%)
  - Medium: 181 (36%)
  - High: 102 (21%)

## Features

| Feature | Description |
|---------|-------------|
| Age | Patient age |
| Gender | Gender (encoded) |
| Smoking | Smoking level (0-10) |
| Alcohol_Use | Alcohol consumption level |
| Obesity | Obesity indicator |
| Family_History | Cancer family history |
| Diet_Red_Meat | Red meat consumption |
| Diet_Salted_Processed | Processed food consumption |
| Fruit_Veg_Intake | Fruit and vegetable intake |
| Physical_Activity | Physical activity level |
| Air_Pollution | Air pollution exposure |
| Occupational_Hazards | Workplace hazard exposure |
| BRCA_Mutation | BRCA gene mutation presence |
| H_Pylori_Infection | H. Pylori infection status |
| Calcium_Intake | Calcium consumption |
| BMI | Body Mass Index |
| Physical_Activity_Level | Activity level score |

## Model Performance

```
Accuracy: 87%

Classification Report:
              precision    recall  f1-score   support

        High       0.89      0.76      0.82        21
         Low       0.93      0.93      0.93        43
      Medium       0.79      0.86      0.83        36

    accuracy                           0.87       100
```

## Top Risk Factors (Feature Importance)

1. **Smoking** - 19.9%
2. **Alcohol Use** - 11.6%
3. **Air Pollution** - 10.9%
4. **Diet (Salted/Processed)** - 9.1%
5. **Diet (Red Meat)** - 5.9%

## Requirements

```
pandas
scikit-learn
xgboost
```

## Installation

```bash
pip install pandas scikit-learn xgboost
```

## Usage

Open and run `CancerRiskFactors.ipynb` in Jupyter Notebook or JupyterLab.

The notebook includes:
1. Data loading and exploration
2. Model training with XGBoost
3. Evaluation metrics and feature importance analysis
4. Example prediction for a new patient

### Example Prediction

```python
new_patient = pd.DataFrame([{
    'Age': 65, 'Gender': 1, 'Smoking': 10, 'Alcohol_Use': 8,
    'Obesity': 4, 'Family_History': 0, 'Diet_Red_Meat': 6,
    'Diet_Salted_Processed': 5, 'Fruit_Veg_Intake': 7,
    'Physical_Activity': 3, 'Air_Pollution': 9, 'Occupational_Hazards': 8,
    'BRCA_Mutation': 0, 'H_Pylori_Infection': 0, 'Calcium_Intake': 4,
    'BMI': 27.5, 'Physical_Activity_Level': 5
}])

# Result: High Risk (75% confidence)
```

## License

MIT License
