# HR Attrition Analytics Project

## Project Overview
This project aims to **analyze HR employee data** to understand factors influencing **employee attrition** and to build a **predictive model** to identify employees at risk of leaving. The goal is to help HR departments make data-driven decisions for employee retention.

---

## Dataset Description
The dataset used in this project is **"WA_Fn-UseC_-HR-Employee-Attrition.csv"**, which includes information on employees such as:

- **Age**: Employee age
- **Department**: Department where the employee works
- **JobRole**: Role of the employee
- **OverTime**: Whether the employee works overtime (Yes/No)
- **MonthlyIncome**: Employee salary
- **YearsAtCompany**: Number of years at the company
- **Attrition**: Whether the employee left the company (Yes/No)
- ...and other relevant HR-related features.

The dataset contains both **numeric** and **categorical features**, which were cleaned and preprocessed before modeling.

---

## Steps Followed

1. **Set up environment**  
   - Installed Python, Jupyter Notebook, and necessary libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`).

2. **Load and explore dataset**  
   - Loaded the CSV into a pandas DataFrame  
   - Explored columns, data types, missing values, and basic statistics  

3. **Data visualization**  
   - Visualized distributions of numeric features (histograms, boxplots)  
   - Count plots for categorical features  
   - Correlation heatmap to identify relationships  

4. **Data cleaning & preprocessing**  
   - Handled missing values  
   - Encoded categorical features using `map` and `get_dummies`  
   - Dropped unnecessary columns (e.g., Employee ID)  
   - Scaled numeric features using `StandardScaler`  

5. **Model building**  
   - Split dataset into training and testing sets (80/20)  
   - Trained a **Logistic Regression** model  
   - Evaluated the model using accuracy, confusion matrix, and classification report  

6. **Model evaluation & insights**  
   - Checked feature importance to identify key factors influencing attrition  
   - Visualized results for better understanding  

7. **Saving the model**  
   - Saved the trained model and scaler using `joblib` for future use  

---

## Model Results & Insights

- **Accuracy:** [Insert your accuracy result here, e.g., 85%]  
- **Key factors influencing attrition:**  
  - Features with **positive coefficients** increase the likelihood of leaving  
  - Features with **negative coefficients** reduce the likelihood of leaving  

- **Example insights:**  
  - Employees working overtime are more likely to leave  
  - Years at company and job satisfaction significantly impact attrition  

---

## Folder Structure


---HR-Attrition-Analytics/
│
├── WA_Fn-UseC_-HR-Employee-Attrition.csv # Dataset
├── HR_Attrition_Notebook.ipynb # Jupyter Notebook with analysis and model
├── attrition_model.pkl # Saved trained model
├── scaler.pkl # Saved scaler for feature scaling
└── README.md # Project documentation

## How to Run

1. Clone or download the repo  
2. Open the notebook `HR_Attrition_Notebook.ipynb` in Jupyter  
3. Run the notebook step by step to reproduce analysis and model  
4. To use the saved model for predictions:

```python
import joblib
model = joblib.load('attrition_model.pkl')
scaler = joblib.load('scaler.pkl')

# Example: predict for new employee data
new_data_scaled = scaler.transform(new_data)
prediction = model.predict(new_data_scaled)


Author

Yuva Abarajith
Data Analyst & Python Developer
Email:abarajithyuva@gmail.com
