# \# Error Analysis

# 

# \## Confusion Matrix

# 

# |              | Predicted Stay | Predicted Churn |

# | ------------ | -------------- | --------------- |

# | Actual Stay  | 158            | 31              |

# | Actual Churn | 31             | 116             |

# 

# TN = 158

# 

# FP = 31

# 

# FN = 31

# 

# TP = 116

# 

# \## False Positive Analysis

# 

# False positives are customers predicted to churn but who actually stayed.

# 

# Business Impact:

# 

# \* Unnecessary retention discounts

# \* Additional marketing cost

# \* Extra customer service effort

# 

# Example Customer Profiles:

# 

# 1\. High recency\_days but returned naturally

# 2\. Low spending customer who remained active

# 3\. Customer with temporary inactivity

# 4\. Customer with low email engagement but retained

# 5\. Customer with multiple support tickets but continued purchasing

# 

# \## False Negative Analysis

# 

# False negatives are customers predicted to stay but who actually churned.

# 

# Business Impact:

# 

# \* Lost revenue

# \* Missed retention opportunities

# \* Reduced customer lifetime value

# 

# Example Customer Profiles:

# 

# 6\. Previously active customer who churned suddenly

# 7\. High spending customer who stopped purchasing

# 8\. Customer with declining engagement not detected

# 9\. Customer with increasing support complaints before churn

# 10\. Customer with reduced website activity before churn

# 

# \## Common Churn Drivers

# 

# Top churn indicators observed:

# 

# \* High recency\_days

# \* Low monetary\_180d

# \* High return\_rate\_180d

# \* High ticket\_count\_90d

# \* High negative\_ticket\_rate\_90d

# \* High last\_visit\_days\_ago

# 

# \## Business Recommendations

# 

# 1\. Monitor customers with increasing inactivity.

# 2\. Trigger retention campaigns for high-risk customers.

# 3\. Improve customer support quality.

# 4\. Re-engage customers with personalized offers.

# 5\. Track model performance regularly and retrain when necessary.

# 

