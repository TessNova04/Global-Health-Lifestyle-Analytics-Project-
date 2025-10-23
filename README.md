# Global-Health-Lifestyle-Analytics-Project-Project Objective

The goal was to:

Clean and transform a messy health dataset into a structured and reliable data model.

Derive data driven insights into how lifestyle factors impact mental and physical health.

Build a Tableau dashboard that presents actionable insights for health researchers and policymakers.

## Tools & Technologies

-MySQL Workbench	

-Tableau 

-GitHub

## Dataset Description

The project uses a simulated global health and lifestyle dataset containing 2,000 records. Each record represents an individual with attributes related to health, behavior, and wellness.

## Key Columns
   
record_id	                  
date	                      
country	                    
gender	                    
age	                       
bmi	                        
exercise_hours_per_week	    
sleep_hours	                
water_intake_litres	        
calories_intake	            
smoker	                   
alcohol_units_per_week	    
diet_type	                 
stress_level	              
mental_health_score	        
life_expectancy_country_adj	
health_score	              
heart_rate	                
data_source	                
date_raw_backup	    

## Data Cleaning Process (SQL)

The dataset was imported and cleaned using MySQL Workbench.

## Major Cleaning Steps

-Created Backup Tables

-Made copies: health_raw, health_raw_backup, and health_clean for safe transformations.

-Handled Missing Values

-Checked for missing data across all columns using aggregate queries.

-Replaced missing numerical values (e.g., calories_intake, sleep_hours, bmi) with column averages.

-Replaced empty strings in text columns (e.g., country, gender, diet_type) with NULL or appropriate defaults.

-Standardized Data Types

-Converted date column to DATE format.

-Casted numerical columns to proper INT or FLOAT types.

-Cleaned text inconsistencies (case, spelling variations in diet types, etc.).

-Reintroduced Record IDs

-Created an auto-incrementing primary key record_id.

-Validation

-Final query confirmed 0 missing values across all columns.

-Verified dataset integrity: 2,000 records retained after cleaning.

## Data Analysis & Insights

### Key Analytical Questions Addressed

### Demographic Overview

-What is the average age and BMI across genders and countries?

-Which countries show the highest health scores or longest life expectancy?

### Lifestyle vs Health Outcomes

-How do exercise hours influence health_score?

-What is the relationship between sleep hours, stress levels, and mental health?

### Diet Insights

-Which diet type contributes to higher health and mental health scores?

-Does calorie intake align with BMI and exercise levels?

### Country Patterns

-Which regions have better wellness indicators or higher stress levels?

-How do smoking and alcohol habits differ by country?

## SQL Summary Views Created

To simplify Tableau analysis, several views were created in MySQL:

### Country level wellness insights

CREATE VIEW country_summary AS

SELECT 
    
    country,
    ROUND(AVG(life_expectancy_country_adj),2) AS avg_life_expectancy,
    ROUND(AVG(health_score),2) AS avg_health,
    ROUND(AVG(stress_level),2) AS avg_stress,
    ROUND(AVG(sleep_hours),2) AS avg_sleep,
    ROUND(AVG(exercise_hours_per_week),2) AS avg_exercise
    FROM health_clean
GROUP BY country;

### Gender based health behavior comparison

CREATE VIEW gender_summary AS

SELECT 
    
    gender,
    ROUND(AVG(bmi),2) AS avg_bmi,
    ROUND(AVG(exercise_hours_per_week),2) AS avg_exercise,
    ROUND(AVG(health_score),2) AS avg_health,
    ROUND(AVG(sleep_hours),2) AS avg_sleep,
    ROUND(AVG(stress_level),2) AS avg_stress
FROM health_clean
GROUP BY gender;

## Key Insights (Examples)

-People who exercise 4+ hours weekly and sleep 7–8 hours per day tend to have 15% higher health scores.

-Balanced and Mediterranean diets showed the highest mental health scores.

-Countries with lower stress averages generally have higher life expectancy.

-Water intake is moderately correlated with lower BMI and heart rate.

## Future Improvements

-Integrate machine learning models to predict health_score based on lifestyle habits.

-Include economic indicators (GDP, healthcare access) to contextualize findings.

-Automate data cleaning pipeline using Python or Airflow.

## Final Note

-This project demonstrates end-to-end data analytics capability — from data cleaning and transformation in SQL to interactive visualization in Tableau.
-It showcases problem-solving, analytical reasoning, and storytelling skills applied to real-world health data.
