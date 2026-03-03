#  House Price Prediction  
### End-to-End Machine Learning Regression Project

This project builds a machine learning model to predict house prices using structured housing data.

The notebook demonstrates a complete ML workflow including:

- Data preprocessing  
- Feature engineering  
- Regularization techniques  
- Hyperparameter tuning  
- Model evaluation  

---

##  Objective

To build an accurate regression model while properly handling:

- Missing values  
- Categorical variables  
- Feature scaling  
- Multicollinearity  
- Overfitting  

The project emphasizes production-style ML pipelines and regularization for better generalization.

---

##  Dataset Overview

The dataset contains property-related features such as:

- Lot Area  
- Overall Quality  
- Year Built  
- Number of Rooms  
- Neighborhood  
- Garage & Basement features  
- Other structural attributes  

**Target Variable:**

```python
SalePrice
```

---

##  Workflow Inside the Notebook

### 1 Data Cleaning & Exploration
- Identified and handled missing values  
- Verified data types  
- Performed exploratory analysis  
- Managed skewness where required  

---

### 2 Preprocessing Pipeline

Implemented using:

- `ColumnTransformer`
- `Pipeline`
- `Scikit-learn`

#### Numerical Features
- Imputation  
- Feature scaling  

#### Categorical Features
- Encoding  

This structured approach:
- Prevents data leakage  
- Keeps preprocessing separate from model training  
- Makes the workflow production-ready  

---

##  Models Implemented

- **Linear Regression**
- **Lasso Regression (L1 Regularization)**

###  Hyperparameter Tuning

Performed using:

```python
GridSearchCV
```

---

##  Regularization Used

### Lasso (L1 Penalty)

- Shrinks coefficients  
- Eliminates irrelevant features  
- Performs automatic feature selection  
- Helps reduce overfitting  

---

##  Model Evaluation

Models were evaluated using:

- R² Score  
- Mean Squared Error (MSE)  
- Cross-validation performance  

Final model selection was based on comparative performance analysis.

---

##  Tech Stack

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

##  Key Takeaways

- Clean ML architecture using pipelines  
- Practical implementation of regularization  
- Hyperparameter tuning using GridSearchCV  
- Strong foundation in regression modeling  

---

##  Project Value

This project demonstrates:

- Applied machine learning fundamentals  
- Proper preprocessing methodology  
- Model comparison & optimization  
- Production-aware coding practices  

It serves as a solid foundational ML project suitable for internships and entry-level AI roles.
