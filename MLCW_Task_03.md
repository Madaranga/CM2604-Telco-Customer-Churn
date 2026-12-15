# Task 3 – AI Ethics and Responsible Machine Learning

## 1. Ethical Strategies During Model Development

### 1.1 Data Privacy and Data Minimization

The project uses a publicly available telecommunications dataset. Customer identifiers were removed before model training because they were unnecessary for predicting customer churn. This reduces the use of irrelevant identifying information and supports data minimization.

However, removing identifiers alone does not guarantee complete anonymization.

### 1.2 Fairness and Bias Mitigation

The dataset contains an imbalance between churned and non-churned customers. Stratified sampling, appropriate evaluation metrics and class-weighting strategies were investigated to reduce the risk of overlooking minority-class customers.

Model performance was also evaluated across gender and senior citizen groups using recall, F1-score and false positive rates to investigate potential disparities.

### 1.3 Transparency and Explainability

The development process was documented through exploratory analysis, preprocessing explanations, model configurations and experimental results.

Random Forest feature importance and permutation importance were used to investigate the contribution of predictor variables to classification performance.

### 1.4 Reliability and Reproducibility

Consistent random states, preprocessing pipelines and stratified cross-validation were used to improve reproducibility and reduce data leakage.

Git version control was used to document implementation changes and maintain a traceable development history.

### 1.5 Responsible Use

The classification models are intended to support customer retention decisions rather than automatically restrict customer access to telecommunications services.

Predictions should be treated as decision-support information rather than definitive judgments about customer behavior.

## 2. Post-Deployment Ethical Strategies

### 2.1 Continuous Performance Monitoring

Model accuracy, precision, recall, F1-score and other relevant metrics should be monitored regularly when actual customer outcomes become available.

Performance deterioration should trigger further investigation and model review.

### 2.2 Data and Concept Drift Detection

Customer behavior, service subscriptions and pricing structures may change over time. Input feature distributions and relationships between predictors and churn should therefore be monitored.

Models should be retrained using representative and appropriately authorized data when significant changes are identified.

### 2.3 Continuous Fairness Monitoring

Model performance should be periodically evaluated across relevant customer groups to identify emerging disparities.

Significant differences in false positive and false negative rates should be investigated and addressed before continued deployment.

### 2.4 Privacy and Security

Customer information should be protected through appropriate access controls, encryption, data retention policies and secure storage.

The organization should comply with applicable data protection requirements.

### 2.5 Human Oversight

Customer retention decisions should remain subject to human review, particularly when predictions may lead to unfavorable customer treatment.

Customers should have appropriate mechanisms to question or challenge consequential automated decisions.

### 2.6 Accountability and Model Governance

Model versions, training datasets, evaluation results and deployment changes should be documented.

Clear responsibilities should be assigned for model monitoring, incident handling, retraining and rollback when unacceptable behavior is identified.

## 3. Limitations

The dataset represents a particular telecommunications customer population and may not generalize to other companies, geographical regions or time periods.

The target variable is imbalanced, making accurate identification of churned customers challenging.

The exploratory analysis was conducted on the complete dataset before the training and testing split. Consequently, the test subset was not entirely unseen during exploratory analysis, although model fitting and hyperparameter optimization were restricted to the training dataset.

Replacing missing total charges with zero relies on an assumption about newly registered customers that could not be independently confirmed.

The dataset does not include detailed customer complaints, service interruptions or historical behavioral changes that may influence churn.

The investigated feature relationships are associative rather than causal.

## 4. Future Enhancements

Future work could investigate additional classification algorithms, such as gradient boosting, and compare their performance with the implemented models.

Class imbalance could be further addressed through resampling techniques applied within cross-validation pipelines.

Classification thresholds could be optimized using validation data and business-specific costs associated with false positive and false negative predictions.

Additional customer behavior and service quality information could improve predictive performance.

External validation using more recent telecommunications datasets would provide stronger evidence of generalization.

Probability calibration, additional explainability techniques and more comprehensive fairness assessments could improve deployment readiness.
