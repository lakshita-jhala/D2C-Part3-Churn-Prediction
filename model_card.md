# \# Model Card

# 

# \## Model Name

# 

# Customer Churn Prediction Model

# 

# \## Business Objective

# 

# The goal of this model is to predict customers who are likely to churn within the next 60 days.

# 

# The business can use these predictions to:

# 

# \* Launch retention campaigns

# \* Reduce customer attrition

# \* Improve customer lifetime value

# \* Allocate marketing resources efficiently

# 

# \## Model Type

# 

# Logistic Regression

# 

# \## Target Variable

# 

# churn\_next\_60d

# 

# \* 1 = Customer churns

# \* 0 = Customer remains active

# 

# \## Training Data

# 

# The model was trained using customer behavior, transaction, engagement, and support metrics.

# 

# Examples:

# 

# \* Recency

# \* Frequency

# \* Monetary value

# \* Product views

# \* Cart additions

# \* Ticket counts

# \* Email engagement

# \* Campaign clicks

# 

# \## Performance Metrics

# 

# | Metric    | Value  |

# | --------- | ------ |

# | Accuracy  | 0.8155 |

# | Precision | 0.8058 |

# | Recall    | 0.7619 |

# | F1 Score  | 0.7891 |

# | ROC AUC   | 0.8827 |

# 

# Selected Threshold: 0.45

# 

# \## Important Features

# 

# Most influential features:

# 

# 1\. recency\_days

# 2\. monetary\_180d

# 3\. return\_rate\_180d

# 4\. ticket\_count\_90d

# 5\. negative\_ticket\_rate\_90d

# 6\. last\_visit\_days\_ago

# 

# \## Business Interpretation

# 

# Customers who have not interacted recently, spend less money, and generate more support issues are more likely to churn.

# 

# \## Risks and Limitations

# 

# \* Customer behavior may change over time.

# \* Model performance can degrade due to data drift.

# \* Predictions should support business decisions and not replace human judgment.

# \* False positives may lead to unnecessary retention offers.

# \* False negatives may cause loss of valuable customers.

# 

# \## Ethical Considerations

# 

# \* No sensitive personal attributes are used.

# \* Predictions should not be used for discriminatory actions.

# \* Customers should be treated fairly regardless of model score.

# 

