## Problem Statement 
A polling institute conducted interviews with 30,000 individuals to gather personal data for the purpose of estimating their income, as stored in the file "data.csv". During this process, various statistical details were collected, encompassing both numerical and categorical features. However, for approximately 25,000 interviewees, the data related to their income is notably unknown. This project's objective is to analyze the provided data, select an appropriate data transformation algorithm, and determine how to handle missing values. Subsequently, a model will be trained using the chosen transformed attributes to predict whether a person's income falls into the <=50K or >=50K category. The learned model will then be applied to the 25,000 individuals whose income group is unknown.

## Dataset
- **Training data:** `data.csv`  
- **Samples:** ~30,000 individuals  
- **Target variable:** Income group (binary classification)  

### Features include:
- Demographics (age, gender, ethnicity, country of origin)
- Education and training background
- Employment type and occupation
- Financial indicators (capital gains/losses)
- Weekly working hours

Some records contain missing values, making preprocessing a critical part of the workflow.

## Methodology

### 1. Data Preprocessing
- Handling missing values
- Encoding categorical variables
- Feature scaling and normalization
- Preparing data for downstream modeling and analysis

### 2. Exploratory Data Analysis
- Distribution analysis of numerical features
- Relationship between income and key demographic/employment variables
- Visual insights through plots and summary statistics

### 3. Modeling
Multiple machine learning models were implemented and evaluated, including:
- Decision Trees
- Ensemble methods (e.g., Bagging, Random Forests)
- Logistic Regression
- Neural Networks

Model configurations were modularized to enable systematic experimentation and comparison.

## Results
- Ensemble-based models achieved the strongest overall performance.
- Decision trees provided clear interpretability, illustrated in `decision_tree_structure.png`.
- The final trained model was used to predict income groups for individuals with unknown income labels.

## Project Directory Tree
```
├── configurations/
│   ├── config.yaml
│   ├── decision_tree_config.yaml
│   ├── bagging_decision_tree_config.yaml
│   ├── random_forest_config.yaml
│   ├── logistic_regression_config.yaml
│   └── neural_network_config.yaml
├── plots/
│   └── decision_tree_structure.png
├── data.csv
└── income_prediction_analysis.ipynb
```
