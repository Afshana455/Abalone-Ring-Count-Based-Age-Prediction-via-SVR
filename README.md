# Abalone Age Prediction using Support Vector Regression (SVR)

## Project Overview
This project predicts the age of an abalone using Support Vector Regression (SVR). Since the exact age of an abalone cannot be observed directly, it is estimated by counting the number of shell rings. The machine learning model learns the relationship between the physical measurements of an abalone and its corresponding number of rings.
The project demonstrates a complete machine learning workflow, including data preprocessing, feature scaling, model training, and performance evaluation using Python and Scikit-learn.

## Dataset
The project uses the Abalone Dataset, which contains physical measurements of abalones.

| Feature | Description |
|---------|-------------|
| Sex | Gender of the abalone (Male, Female, Infant) |
| Length | Longest shell measurement (mm) |
| Diameter | Perpendicular shell measurement (mm) |
| Height | Height with meat in shell (mm) |
| Whole Weight | Whole abalone weight (g) |
| Shucked Weight | Weight of meat (g) |
| Viscera Weight | Gut weight after bleeding (g) |
| Shell Weight | Shell weight after drying (g) |

### Target Variable
Rings – Number of shell rings, used as an indicator of the abalone's age.

## Dataset Sample
<img width="865" height="448" alt="Screenshot 2026-06-30 124722" src="https://github.com/user-attachments/assets/046a7904-7fe7-409f-9735-9fb8b9de19d7" />

## Statistical Summary 
<img width="996" height="375" alt="Screenshot 2026-06-30 124740" src="https://github.com/user-attachments/assets/ffe9643d-3b38-4182-a2fc-e92d10fda633" />

## Technologies Used
Python  
Pandas  
NumPy  
Matplotlib  
Scikit-learn  

## Workflow
1.Load the dataset using Pandas.
2.Perform exploratory data analysis (EDA).  
3.Encode the categorical Sex feature using LabelEncoder.  
4.Split the dataset into training and testing sets.  
5.Standardize the numerical features using StandardScaler.  
6.Train an SVR (Support Vector Regression) model with an RBF kernel.  
7.Predict the number of rings for the test data.  
8.Evaluate the model using Mean Squared Error (MSE) and R² Score.  

