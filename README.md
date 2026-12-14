# Woodland Hospital – Patient Data Analysis

## Project Overview
A data preparation and statistical analysis project using **IBM SPSS Modeler** and a simulated dataset of 700 patient records based on Woodland Hospital.

The project explores relationships between patient characteristics, treatment costs, and hospital service outcomes.

## Objectives
- Import and prepare hospital patient data.
- Identify invalid age values and create a cleaned age field (`AGE_CLEAN`).
- Compare treatment costs across patient severity levels.
- Examine the relationship between waiting time and patient satisfaction.
- Examine the relationship between patient age and length of hospital stay.

## Analyses Performed

| Analysis | SPSS Modeler node / technique |
|---|---|
| Severity vs Treatment Cost | Means node – compares average treatment costs across severity groups |
| Waiting Time vs Patient Satisfaction | Statistics node – descriptive statistics and Pearson correlation |
| Age vs Length of Stay | Statistics node – descriptive statistics and Pearson correlation |

## Nodes Used

| Node | Purpose |
|---|---|
| Variable File | Imports the CSV dataset. |
| Type | Defines field roles and measurement levels. |
| Derive | Creates `AGE_CLEAN` by converting invalid ages into missing values. |
| Table | Displays records for inspection. |
| Means | Compares group averages. |
| Statistics | Calculates descriptive statistics and correlations. |

The Filler node was explored but was **not used** in the final workflow. Missing values were not imputed as part of this project.

## Dataset
- 700 patient records
- 17 variables
- Includes patient demographics, admission details, treatment costs, insurance information, satisfaction ratings, and readmission information.

## Tools Used
- IBM SPSS Modeler
- CSV dataset

## Disclaimer
This project uses **synthetic data** created for educational and practical purposes. It does not contain actual Woodland Hospital patient records.

## Learning Outcome
Practised data import, field measurement setup, data transformation, data inspection, group mean comparison, and correlation analysis using IBM SPSS Modeler.
