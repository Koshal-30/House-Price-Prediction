# House-Price-Prediction
House Price Prediction – Model Notebook
This notebook contains the complete end-to-end machine learning workflow for predicting house prices using structured housing data.

It includes data preprocessing, feature engineering, model training, hyperparameter tuning, and evaluation using regularized regression models.
To build a robust regression model that predicts house prices accurately while handling:

Missing values

Categorical variables

Feature scaling

Multicollinearity

Overfitting

The notebook emphasizes proper ML pipeline usage and regularization techniques.

Dataset Overview
The dataset consists of housing-related features such as:

Lot Area

Overall Quality

Year Built

Number of Rooms

Neighborhood

Garage & Basement features

And other structural attributes

Target variable:SalePrice

Workflow Inside the Notebook
1️⃣ Data Cleaning & Exploration
Identified missing values

Checked data types

Basic exploratory analysis

Handled skewness where necessary

Preprocessing Pipeline
Used ColumnTransformer and Pipeline from Scikit-learn to ensure:

Numerical features → Imputation + Scaling

Categorical features → Encoding

Clean separation of preprocessing & model training

This approach makes the workflow production-ready and prevents data leakage.

Models Implemented
Linear Regression


Lasso Regression (L1 Regularization)

Hyperparameter tuning was performed using:GridSearchCV

Regularization Concept Used
Lasso (L1 Penalty)
Shrinks coefficients

Can eliminate irrelevant features

Performs automatic feature selection
Model Evaluation Metrics
Models were evaluated using:

R² Score

Mean Squared Error (MSE)

Cross-validation performance

Model comparison was performed to determine the best-performing approach.







