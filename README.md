# Credit Scoring Model

## 📌 Project Overview

This project was developed as part of the **CodeAlpha Machine Learning Internship**. The objective is to build a machine learning model that predicts a customer's credit score category (**Good**, **Standard**, or **Poor**) based on financial and credit-related information.

The project follows a complete machine learning workflow, including data preprocessing, feature encoding, model training, evaluation, visualization, model comparison, and saving the best-performing model.

---

## 🎯 Objective

To classify customers into one of the following credit score categories:

- Good
- Standard
- Poor

using machine learning algorithms.

---

## 📂 Dataset

The dataset contains customer financial and credit-related information.

### Files

- `train.csv` – Used for training and evaluating the models.
- `test.csv` – Provided with the dataset for making predictions on unseen data.

### Target Variable

- `Credit_Score`

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Pickle

---

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Removed unnecessary columns (`ID`, `Customer_ID`, `Name`, `SSN`)
- Handled missing values
- Cleaned inconsistent values and special characters
- Converted numerical columns to appropriate data types
- Applied Label Encoding to categorical features
- Split the dataset into training and testing sets (80:20)

---

## 🤖 Machine Learning Models

The following algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

---

## 📊 Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | **18.06%** |
| Decision Tree | **67.34%** |
| Random Forest | **77.73%** |

🏆 **Best Model:** Random Forest Classifier

---

## 📈 Visualizations

The notebook includes the following visualizations:

- Model Accuracy Comparison
<img width="695" height="529" alt="image" src="https://github.com/user-attachments/assets/c0d1c691-a34e-420d-9af7-94573f17a805" />

- Random Forest Confusion Matrix
<img width="589" height="516" alt="image" src="https://github.com/user-attachments/assets/97baeeb9-ee43-4b0d-b947-22fcf639aab1" />

- Feature Importance Graph (Top 10 Features)
<img width="962" height="759" alt="image" src="https://github.com/user-attachments/assets/23ffe179-6263-4aa8-b482-f0ed451a656f" />

---

## 💾 Model Saving

The best-performing model was saved using the Pickle library as:

`credit_scoring_model.pkl`

The saved model was successfully loaded and used to make predictions.

---

## 📁 Project Structure

```
CodeAlpha_CreditScoring/
│
├── data/
│   ├── train.csv
│   └── test.csv
│
├── Credit_Scoring_Model.ipynb
├── credit_scoring_model.pkl
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ▶️ How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Credit_Scoring_Model.ipynb`.

5. Run all cells in sequence.

---


## 📌 Conclusion

Three machine learning models were implemented and evaluated for credit score classification.

Among them, the **Random Forest Classifier** achieved the highest accuracy of **77.73%**, making it the most effective model for this dataset.

This project demonstrates the complete machine learning pipeline, from preprocessing and feature engineering to model evaluation and deployment.

---

## 👩‍💻 Author

**Samaira Khan**

CodeAlpha Machine Learning Internship
