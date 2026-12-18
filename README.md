# NYC-311-Service-Requests-Analysis
# Unequal Resolution of Urban Public Service Requests: Evidence from NYC's 311 Data

## Project Overview

This project analyses New York City's 311 service requests from July to September 2026 to understand patterns in public complaints, geographical differences in service demand, and variations in request resolution.

Using PySpark, the analysis examines complaint categories, borough-wise distribution, resolution times, and factors associated with request closure. A Random Forest classification model is also developed to examine the prediction of request closure status.

## Objectives

- Identify the most frequently reported service complaints.
- Examine the geographical distribution of service requests across NYC boroughs.
- Analyse service request resolution times and their variation.
- Investigate associations between request characteristics and closure status.
- Evaluate the performance of a Random Forest classification model.

## Dataset

**Source:** NYC Open Data – 311 Service Requests from 2020 to Present.

**Study Period:** July–September 2026.

The dataset initially contained 996,033 observations and 8 variables. Following data cleaning and preprocessing, the working dataset contained 994,975 observations and 11 variables.

## Tools and Technologies

- Python
- PySpark
- Google Colab
- Pandas
- Matplotlib / Seaborn
- Scikit-learn

## Methodology

1. **Data Cleaning:** Removed duplicate records, handled missing values, and addressed invalid resolution times.
2. **Exploratory Data Analysis:** Examined complaint frequencies, borough-wise distributions, and resolution time patterns.
3. **Statistical Analysis:** Used the Kruskal-Wallis test and Chi-square test to examine differences and associations in the data.
4. **Machine Learning:** Developed a Random Forest classification model to predict service request closure status.
5. **Model Evaluation:** Evaluated classification performance using accuracy, precision, recall, and F1-score.

## Key Findings

- Illegal Parking was the most frequently reported complaint, with 153,456 requests.
- Brooklyn recorded the highest number of service requests, with 314,303 observations.
- The median resolution time was approximately 5.65 hours.
- The Kruskal-Wallis test statistic was 132.83, indicating differences in resolution time distributions across the groups examined.
- The Chi-square test statistic was 5,332.06, indicating an association between the categorical variables examined.

## Machine Learning Results

A Random Forest classifier was used to predict service request closure status.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 93.25% |
| Precision | 93.56% |
| Recall | 93.25% |
| F1-score | 90.78% |

Although the model achieved high overall performance, it had difficulty identifying requests in the Not Closed category, correctly classifying only 1,990 out of 15,374 such cases. This highlights the importance of examining class-specific performance rather than relying solely on overall accuracy.

## Limitations

- The analysis covers only a three-month period.
- The classification model showed weaker performance in identifying requests that were not closed.
- The analysis identifies statistical associations and patterns but does not establish causal relationships.
- The findings are based on the available recorded service request data.

## Project Team

- Manasvi Jadhav
- Abhistha Sett

## Conclusion

The analysis highlights differences in service request volumes and resolution patterns across complaint categories and geographical areas in New York City. The classification exercise also demonstrates the importance of evaluating model performance across individual classes, particularly when dealing with imbalanced datasets.

This project provided practical experience in large-scale data processing, exploratory analysis, statistical testing, and machine learning using PySpark and Python.
