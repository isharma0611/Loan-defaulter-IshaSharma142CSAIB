# Loan Approval Prediction using Machine Learning

## 📌 Project Overview
This project predicts whether a loan application should be approved or rejected using Machine Learning. A Random Forest Classifier is trained on a credit risk dataset to analyze applicant details and classify loan applications based on their risk.

---

## 🎯 Objectives
- Predict loan approval status.
- Analyze the factors affecting loan approval.
- Evaluate the performance of the machine learning model.
- Visualize feature importance and model accuracy.

---

## 📂 Dataset
**Dataset:** `credit_risk_dataset.csv`

The dataset contains information such as:
- Applicant Age
- Annual Income
- Home Ownership
- Employment Length
- Loan Amount
- Loan Intent
- Loan Grade
- Interest Rate
- Loan Percent Income
- Credit History Length
- Previous Loan Defaults
- Loan Status (Target Variable)

---

## 🛠 Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🤖 Machine Learning Model
The project uses the **Random Forest Classifier** for classification.

### Steps Performed
1. Load the dataset.
2. Data preprocessing.
3. Encode categorical variables.
4. Split the dataset into training and testing sets.
5. Train the Random Forest model.
6. Predict loan approval.
7. Evaluate model performance.
8. Visualize results using confusion matrix and feature importance.

---

## 📊 Model Evaluation
The model is evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report

---

## 📈 Visualizations
The notebook includes:
- Confusion Matrix Heatmap
- Feature Importance Bar Chart

These visualizations help understand model performance and identify the most influential features for loan approval.

---

## 📦 Installation

Clone the repository:

```bash
git clone <repository-link>
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

Run the Jupyter Notebook:

```bash
jupyter notebook
```

---

## ▶️ How to Run
1. Download the dataset (`credit_risk_dataset.csv`).
2. Update the dataset path in the notebook if required.
3. Open the notebook in Jupyter.
4. Execute all cells sequentially.

---

## 📁 Project Structure

```
Loan-Approval-Prediction/
│
├── ISHASHARMA142CSAIB(2).ipynb
├── credit_risk_dataset.csv
├── README.md
└── requirements.txt (optional)
```

---

## 🚀 Future Improvements
- Hyperparameter tuning for better accuracy.
- Compare multiple machine learning algorithms.
- Deploy the model using Flask or Streamlit.
- Create a user-friendly web interface for loan prediction.

---

## 👩‍💻 Author
**Isha Sharma**

---

## 📄 License
This project is developed for educational and academic purposes.
