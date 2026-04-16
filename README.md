# Coffee Consumption, Stress, and Workplace Productivity Analysis

A statistical modeling project that examines how coffee consumption, stress levels, sleep duration, and demographic factors relate to workplace productivity.

## Project Summary
This project analyzes the relationship between coffee consumption and workplace productivity using a structured statistical workflow in R. The study evaluates whether coffee intake remains associated with productivity after accounting for stress, sleep, age, and gender.

Using survey data from 200 participants, the analysis combines exploratory data analysis, correlation analysis, and multiple linear regression to identify the strongest predictors of productivity and interpret their practical implications.

## Objective
The goal of this project is to quantify the relationship between coffee consumption and workplace productivity and determine whether coffee remains a meaningful predictor after controlling for other relevant variables.

## Dataset
- **Sample size:** 200 participants
- **Target variable:** Productivity Score
- **Predictors considered:** Cups of Coffee, Coffee Type, Stress Level, Hours of Sleep, Age, and Gender
- **Methodology:** Exploratory data analysis, correlation analysis, multiple linear regression, model selection, and holdout validation

## Methods
The analysis includes:
- Exploratory Data Analysis (EDA)
- Correlation analysis
- Multiple linear regression
- Stepwise model selection using AIC
- Multicollinearity assessment
- 80/20 train-test validation

## Final Model
The final regression model retained three key predictors:
- **Coffee Consumption**
- **Stress Level**
- **Age**

### Final equation
`Productivity Score = 48.49 + 0.06 × Age + 0.84 × Stress Level + 2.23 × Cups of Coffee`

## Key Results
- **Coffee consumption** was the strongest predictor in the final model
- Each additional cup of coffee was associated with an estimated **2.23-point increase** in productivity score
- **Stress level** showed a significant positive association with productivity
- **Age** showed a marginal positive effect
- Final model performance:
  - **R-squared:** 0.389
  - **RMSE:** 4.94

## Main Insights
- Higher coffee consumption was associated with higher productivity scores
- Regular coffee drinkers showed higher average productivity than occasional drinkers
- Stress had a positive relationship with productivity in this dataset, consistent with the idea of moderate “eustress”
- Sleep showed little direct correlation with productivity in the final analysis

## Tools and Technologies
- **R**
- **tidyverse**
- **corrplot**
- **car**
- **MASS**
- **caret**
- **lmtest**

## Repository Structure
- `src/` — analysis source file
- `reports/` — final project report
- `README.md` — project overview and findings

## Limitations
- Observational study design, so causal conclusions cannot be made
- Self-reported measures may introduce bias
- Sample size is limited to 200 participants
- Few participants consumed high amounts of coffee

## Authors
**Nikhil Kumar**  
M.S. Statistics (Data Science), California State University, East Bay

**Manish Parmar**  
California State University, East Bay
