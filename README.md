India Crime Analysis and Future Crime Prediction
About the Project :-
This is my first Data Analysis and Machine Learning project. In this project, I used Python to analyse crime data from India covering the years 2020 to 2024.
The main goal is to explore crime patterns, understand trends, analyse different factors related to crimes, and use Machine Learning models to estimate future crime counts.

Project Objectives:-

1.Analyse crime data from different cities.
2.Identify patterns in crime categories.
3.Study yearly and monthly crime trends.
4.Explore the relationship between crime types, victim demographics, weapons used, and case closure status.
5.Apply Machine Learning models to predict crime counts.
6.Estimate future crime trends for 2026, 2027, and 2028.

Dataset Information:-

The dataset contains crime records from 2020 to 2024.

Some important columns include:

- Report Number
- Date Reported
- Date of Occurrence
- Time of Occurrence
- City
- Crime Code
- Crime Description
- Victim Age
- Victim Gender
- Weapon Used
- Crime Domain
- Police Deployed
- Case Closed
- Date Case Closed

Technologies and Libraries Used

Python – Programming language
Pandas – Data cleaning and manipulation
NumPy – Numerical operations
Matplotlib – Data visualization
Seaborn – Statistical data visualization
Scikit-learn – Machine Learning models
Google Colab – Development environment

Exploratory Data Analysis (EDA)

I performed Exploratory Data Analysis using Python to understand the dataset and explore different crime patterns.

The analysis included:

Checking missing values and duplicate records.
Analysing crime descriptions and crime frequency.
Studying crime distribution across different cities.
Analysing case closure status.
Exploring weapon usage in crime records.
Comparing crime types with victim gender.
Studying victim age distribution across crime categories.
Analysing the relationship between cities and crime types using a heatmap.
Exploring yearly and monthly crime trends.
Using a 3-month moving average to observe monthly trends.

Machine Learning

I applied three Machine Learning regression models to estimate crime counts.

The dataset was grouped by Year, City, and Crime Description.

The data was divided into:
Training Data: Years 2020–2022
Testing Data: Years 2023–2024

Categorical features such as City and Crime Description were encoded using One-Hot Encoding.

Models Used

1. Linear Regression
2. Random Forest Regressor
3. Gradient Boosting Regressor

Model Performance

The following results were obtained from the model comparison:

| Model | MAE | R² Score |

Linear Regression | 4.56 | 0.657 |
Random Forest | 5.99 | 0.558 |
Gradient Boosting | 4.97 | 0.692 |

Model Findings

Gradient Boosting achieved the highest R² score of **0.692**.
Linear Regression achieved the lowest MAE of **4.56**.
Random Forest achieved an R² score of **0.558**.

Based on these results, Gradient Boosting performed best in terms of R², while Linear Regression performed best in terms of MAE.

Future Crime Prediction:-

I used the Gradient Boosting model to estimate crime counts for:

2026
2027
2028

The predictions were generated using Year, City, and Crime Description.

I also explored future predictions at the city level to compare estimated crime counts across different cities.

Project Learning

Through this project, I gained practical experience in:

Data cleaning and preprocessing.
Handling missing values.
Exploratory Data Analysis.
Data visualization.
Feature encoding.
Training and evaluating Machine Learning models.
Comparing regression models using MAE and R² scores.
Making future predictions.

Conclusion

This project helped me understand how Python and Machine Learning can be used to analyse crime data and explore possible future trends.

As my first project, it has been a great learning experience. I look forward to improving my skills and working on more real-world data analysis projects.

Feedback

I would love to receive feedback, suggestions, and recommendations to improve this project.

Thank you for visiting my repository!


Project by: Shivam Rathore
