# Predicting Game Ratings Using Machine Learning

This project applies a data-driven machine learning approach to understand the factors that influence game ratings for **Player Quest Conquer (PQC)**. The goal of the analysis was to identify the key variables affecting **Average_Rating** and provide business recommendations that could help improve game performance, user satisfaction, and profitability.

## Project Overview

Game ratings play a critical role in the success of digital games, influencing customer interest, engagement, and long-term business performance. In this project, I used **exploratory data analysis (EDA)** and **linear regression modelling** to examine how game-related features such as complexity, play time, popularity, and ownership influence average ratings.

The analysis was designed to support better decision-making for game developers, business consultants, and strategic teams by converting raw data into actionable business insights.

---

## Business Problem

PQC wanted to understand why most game ratings were concentrated between **4 and 8 out of 10**, instead of consistently performing above 8. The key business challenge was to identify which product and engagement factors were driving ratings and how those insights could be used to improve game quality and profitability.

---

## Dataset

- **Dataset size:** 24,813 records  
- **Total columns:** 17  
- **Target variable:** `Average_Rating`  

### Example features used
- `Average_Complexity`
- `Average_Play_Time`
- `HighInterest_Number`
- `Interest_Number`
- `Game_Type_Numeric`
- `Trader_Number`
- `Owner_Number`

---

## Tools and Techniques

- **Python**
- **Pandas**
- **Data Cleaning**
- **Exploratory Data Analysis**
- **Data Visualisation**
- **Linear Regression**
- **Model Evaluation Metrics**

---

## Project Workflow

### 1. Business Understanding

The project started by defining the business objective: improving PQC's average game ratings through data analysis and predictive modelling.

---

### 2. Data Understanding and Cleaning

The dataset was reviewed and cleaned to improve analysis quality. This included:

- removing irrelevant columns such as `Game_ID` and `Game_Name`  
- handling missing values  
- converting categorical variables into numerical format  
- formatting floating-point values for consistency  

---

### 3. Exploratory Data Analysis

I performed univariate, bivariate, and multivariate analysis to understand the structure of the data and the relationships between variables.

#### Distribution of Game Ratings

<img width="297" height="233" alt="Avergae ratting (1)" src="https://github.com/user-attachments/assets/2d418f11-efa0-4fbc-8b0b-362edd0b5970" />
<img width="295" height="237" alt="average rating(2)" src="https://github.com/user-attachments/assets/7cc5c3e8-e2f5-4f85-b5aa-a9beafe2cfc4" />


#### Relationship: Rating vs Play Time

<img width="306" height="244" alt="rating vs playtime" src="https://github.com/user-attachments/assets/1692e5ca-e978-4245-8468-786b5dfb8c69" />

#### Relationship: Rating vs Complexity

<img width="201" height="158" alt="rating vs complexity" src="https://github.com/user-attachments/assets/bec71c94-5034-4dab-bb94-342e09575b60" />

#### Correlation Between Features

<img width="516" height="468" alt="Heatmap" src="https://github.com/user-attachments/assets/7ec32189-6b18-47b8-9bd9-ac42ddba4232" />


Some key patterns explored included:

- distribution of game ratings  
- relationship between rating and play time  
- relationship between rating and complexity  
- differences in ratings by game type  
- correlations across gameplay and popularity metrics  

---

### 4. Machine Learning Model

A **Linear Regression** model was built to predict `Average_Rating`.

- **Train-test split:** 80% training / 20% testing  
- **Random state:** 2024  

---

## Model Performance

The linear regression model delivered the following results:

- **R² Score:** 0.21  
- **MAE:** 0.861  
- **RMSE:** 1.304  

---

## Key Findings

- **Interest_Number** was the strongest predictor of game rating  
- **Average_Complexity** had a positive influence on ratings  
- **Average_Play_Time** showed a weak positive relationship with ratings  
- Premium games generally performed better than base games  
- Variables such as `Trader_Number` and `Owner_Number` had relatively limited influence  

### Correlation Insights

- `Average_Play_Time` and `Average_Rating`: weak positive relationship  
- `Average_Complexity` and `Average_Rating`: moderate positive relationship  

---

## Business Recommendations

Based on the analysis, the following recommendations were proposed for PQC:

- increase player engagement through new content, events, and community-building  
- optimise game complexity to align with player preferences  
- implement real-time monitoring systems for rating and feedback analysis  
- build an internal dashboard for ongoing performance tracking  
- collect richer player demographic and market trend data for deeper modelling  

---

## Limitations

- linear regression assumes a linear relationship between variables  
- the model is sensitive to outliers  
- the dataset may not fully capture qualitative player sentiment or behavioural context  
- additional non-linear models may perform better  

---

## Future Improvements

To improve the project further, future work could include:

- using advanced models such as Random Forest or XGBoost  
- adding player feedback and sentiment data  
- engineering more behavioural and popularity-based features  
- improving outlier handling and feature selection  
- building an interactive dashboard to support real-time decision-making  

---

## Outcome

This project demonstrates how machine learning can be used to solve a practical business problem by identifying what drives product performance. It highlights my ability to combine **business understanding, data cleaning, exploratory analysis, and predictive modelling** to generate actionable insights.

---

## Author

**Nishant Jawa**  
