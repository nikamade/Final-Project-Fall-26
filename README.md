
# Consumer Product Safety and Childhood Injuries in the United States, 2025

## Project Overview

This project analyzes consumer product-related injuries among children ages 0 to 17 in the United States in 2025. The main goal is to identify common injury patterns, better understand product safety, and support childhood injury prevention.

## Author

Monique Madinko Epse Kamgui  
Montgomery College  
DATA 205 – Data Science Capstone  
Fall 2026

## Data Sources

- CPSC National Electronic Injury Surveillance System (NEISS), 2025
- CPSC Product Recalls, 2025
- U.S. Census Bureau Population Data, 2025

## Project Objectives

- Identify products associated with childhood injuries.
- Identify the most common injury diagnoses and injured body parts.
- Compare injury diagnoses, injury rates, and injury severity across age groups.
- Analyze product recall hazards, monthly trends, and hazards by country of manufacture.
- Build a Random Forest model to predict injury diagnoses using age and product.

## Methodology

1. Data ingestion and cleaning
2. Feature engineering
3. Exploratory data analysis (EDA)
4. Predictive modeling using Random Forest
5. Model evaluation and interpretation
6. Final report and recommendations

## Key Findings

- Football was associated with the highest estimated number of childhood injuries (256,285).
- Laceration was the most common specified injury diagnosis.
- The head was the most frequently injured body part.
- The most common injury diagnosis varied across age groups.
- Children ages 0–4 had the highest estimated injury rate, with 7,944 injuries per 100,000 children.
- Most injuries were classified as non-severe across all age groups.
- Burn was the most frequently identified product recall hazard.
- October had the highest number of product recalls (51).
- Recall hazards varied by country of manufacture.
- The Random Forest model achieved an accuracy of 42.08% using age and product.
- Product was the most important feature in the predictive model.

## Repository Structure

| Folder | Description |
|---|---|
| data/raw/ | Original NEISS dataset |
| data/external/ | Additional datasets and NEISS codes |
| data/processed/ | Cleaned datasets |
| docs/sources/ | Data sources documentation |
| docs/references/ | Tools and technical references |
| ingestion/ | Data ingestion and cleaning |
| eda/ | Exploratory data analysis, visualizations, and interpretations |
| models/ | Predictive modeling, evaluation, and documentation |
| reports/plan/ | Project plan |
| reports/interim/ | Progress report slides |
| reports/final/ | Final report and final presentation |

## Tools and Technologies

- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- GitHub

## Project Limitations

- The analysis focuses on one year of data.
- NEISS includes injuries treated in hospital emergency departments.
- The product recalls dataset does not provide enough child-specific information and was analyzed separately.
- The predictive model has difficulty predicting some rare injury diagnoses.
- Additional relevant variables are needed to improve model performance.

## Final Report

The final report is available in the [reports/final](reports/final/) folder.

It contains six pages, ten research questions, eleven visualizations, key findings, limitations, and recommendations.

## Conclusion

This project shows how data science can help identify childhood injury patterns and support injury prevention.

Age and product provide useful information, but they are not enough to accurately predict injury diagnoses. In the future, I would like to explore additional variables, test other machine learning algorithms, and use different techniques to improve model performance.

## Acknowledgments

I would like to thank Professor Rachel Saidi, Professor Mais Alraee, and Professor Rebin Muhammad for their guidance and support throughout my Data Science studies at Montgomery College.
