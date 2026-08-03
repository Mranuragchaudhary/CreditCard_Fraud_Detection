# Credit Card Fraud Detection

A machine learning project that detects fraudulent credit card transactions using **Logistic Regression**. The project focuses on data preprocessing, handling class imbalance, model training, and performance evaluation for binary classification.

---

## Project Overview

Credit card fraud detection is a highly imbalanced classification problem where fraudulent transactions represent only a small fraction of all transactions. This project develops a Logistic Regression model to classify transactions as **Fraudulent** or **Legitimate** using transaction features.

---

## Features

- Data preprocessing and cleaning
- Handling imbalanced dataset
- Feature and target separation
- Train-Test Split
- Logistic Regression model
- Model training and prediction
- Accuracy evaluation

---

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Structure

```
Credit-Card-Fraud-Detection/
│── Project_code.ipynb
│── README.md
│── requirements.txt
│── .gitignore
```

---

## Dataset

The dataset is **not included** in this repository because it exceeds GitHub's 100 MB file size limit.

Download the **Credit Card Fraud Detection Dataset** from Kaggle and place the file `creditcard.csv` in the project directory before running the notebook.

Expected folder structure:

```
Credit-Card-Fraud-Detection/
│── Project_code.ipynb
│── creditcard.csv
│── README.md
│── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Credit-Card-Fraud-Detection.git
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Project_code.ipynb` and run all cells.

---

## Machine Learning Workflow

1. Load the dataset
2. Data preprocessing
3. Handle class imbalance
4. Split the dataset into training and testing sets
5. Train Logistic Regression model
6. Predict transaction classes
7. Evaluate model performance

---

## Results

The model successfully classifies credit card transactions into **Fraudulent** and **Legitimate** categories using supervised machine learning techniques.

---

## Future Improvements

- Random Forest Classifier
- XGBoost
- LightGBM
- SMOTE for class balancing
- Hyperparameter tuning
- Cross-validation
- ROC-AUC optimization

---

## Author

**Anurag Kumar Chaudhary**

M.Sc. Statistics, IIT Kanpur  
B.Sc. (Hons.) Statistics, Banaras Hindu University

---

## License

This project is intended for educational and research purposes.
