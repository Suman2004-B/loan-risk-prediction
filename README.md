# Loan Risk Prediction using Decision Tree

## Project Overview
This is a Machine Learning project that predicts customer loan risk categories using a Decision Tree Classifier.

The project uses Python, Pandas, Scikit-learn and Streamlit.

## Risk Categories
- Low Risk
- Medium Risk
- High Risk
- Very High Risk

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
- Streamlit

## Machine Learning Workflow
1. Load and explore the dataset.
2. Handle missing values.
3. Detect and remove outliers using the IQR method.
4. Separate input features and target variable.
5. Split the data into training and testing sets.
6. Perform hyperparameter tuning using GridSearchCV.
7. Train the Decision Tree Classifier.
8. Evaluate the model using accuracy, confusion matrix and classification report.
9. Save the trained model using Joblib.

## Model Performance
- Algorithm: Decision Tree Classifier
- Hyperparameter tuning: GridSearchCV
- Test Accuracy: 99.48%

## Project Structure
```text
loan-risk-prediction/
│
├── decision_tree.csv
├── train_dec_tree.py
├── streamlit_app.py
├── decision_tree_model.pkl
└── requirements.txt
```

## How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/Suman2004-B/loan-risk-prediction.git
```

### 2. Navigate to the project folder
```bash
cd loan-risk-prediction
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application
```bash
streamlit run streamlit_app.py
```

## Application Features
- Customer information input.
- Loan risk category prediction.
- Interactive Streamlit interface.
- Decision Tree based multi-class classification.

## Author
Suman Bera

GitHub: https://github.com/Suman2004-B
