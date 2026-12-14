# LoanLens

**Check your home loan eligibility in seconds.**

LoanLens is a web application that takes an applicant's profile and returns an approval or rejection decision from a trained machine learning model. Users register, sign in, fill in an 11-field form and see the result on the same page.

---

## Overview

A lender has to decide quickly whether an applicant is likely to be approved. LoanLens automates that first check:

- Applicants create an account and sign in.
- They enter personal, financial, credit and property details.
- The model predicts whether the loan would be approved and the page shows a clear green (eligible) or red (not eligible) result.

The interface uses a responsive dark navy and gold theme and works on desktop and mobile screens.

---

## How It Works

1. **Register.** A user creates an account with a username (4 to 20 characters) and a password (4 to 20 characters). Passwords are hashed with bcrypt before they are stored in MySQL.
2. **Sign in.** Flask-Login manages the session and protects the prediction page.
3. **Enter details.** The prediction form collects 11 applicant inputs.
4. **Predict.** The Flask app passes the inputs to the trained model, which returns 1 (approved) or 0 (not approved).
5. **See the result.** The page shows whether the applicant is eligible for a loan.

---

## The Model

The model was built and trained in a Jupyter notebook and saved as `model.pkl`.

| Item | Detail |
|---|---|
| Algorithm | AdaBoost classifier |
| Weak learner | Decision tree with `max_depth=1` (stumps) |
| Ensemble size | 50 estimators, learning rate 1.0 |
| Dataset | Kaggle loan prediction dataset, 614 applications with 13 columns |
| Cleaning | Rows with missing values dropped (480 rows kept), `loan_id` removed |
| Encoding | Categorical columns mapped to integers |
| Split | 70% training / 30% testing (`random_state=42`) |
| Class balancing | SMOTE applied to the training split only |
| Test accuracy | 78.5% on 144 held-out applications |

### Prediction algorithm

The prediction algorithm is **AdaBoost** (Adaptive Boosting), an ensemble method that combines many weak classifiers into one strong one. It trains its 50 decision stumps one after another. After each round, the applications that were classified wrongly receive a higher weight, so the next stump focuses on the harder cases. Each stump also receives a vote weight based on its error rate. For a new applicant, every stump votes and the weighted majority decides the result: approved (1) or not approved (0).

### Evaluation

The model is evaluated with a **hold-out test set**: 30% of the cleaned data (144 applications) is kept aside and never used for training. SMOTE is applied only to the training split, so the test set stays unchanged. Performance is measured with:

- **Accuracy**, the share of test applications classified correctly (78.5%).
- **Confusion matrix**, which shows correct and incorrect predictions for each class:

| | Predicted not approved | Predicted approved |
|---|---|---|
| **Actually not approved** | 20 | 24 |
| **Actually approved** | 7 | 93 |

---

## Tech Stack

| Layer | Tools |
|---|---|
| Web framework | Flask, Jinja2 |
| Authentication | Flask-Login, Flask-WTF, WTForms, Flask-Bcrypt |
| Database | MySQL, Flask-SQLAlchemy, SQLAlchemy, PyMySQL |
| Machine learning | scikit-learn, NumPy, SciPy |
| Frontend | HTML and CSS templates, Playfair Display and DM Sans fonts |

---

## Prediction Inputs

| Field | Description |
|---|---|
| Gender | Male / Female |
| Married | Yes / No |
| Dependents | Number of dependents |
| Education | Graduate / Not Graduate |
| Self_Employed | Yes / No |
| ApplicantIncome | Monthly income ($) |
| CoapplicantIncome | Co-applicant monthly income ($) |
| LoanAmount | Requested loan amount ($) |
| Loan_Amount_Term | Loan term in months |
| Credit_History | 1 = good, 0 = poor |
| Property_Area | Urban / Semiurban / Rural |

---

## Project Structure

```
proj01/
├── app.py              # Flask app & routes
├── model.pkl           # Trained ML model
├── requirements.txt    # Python dependencies
└── templates/
    ├── base.html       # Shared layout & styles
    ├── home.html       # Landing page
    ├── login.html      # Sign-in page
    ├── register.html   # Registration page
    └── predict.html    # Prediction form & results
```

---

## Getting Started

### Prerequisites

- Python 3.9+
- MySQL Server (running locally)

### 1. Create the database

```sql
CREATE DATABASE login_store;
```

The `user` table is created automatically the first time the app starts.

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set your database credentials

In `app.py`, update the connection string if needed:

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql+pymysql://root:root@localhost/login_store'
```

Replace `root:root` with `<your_username>:<your_password>`.

### 4. Start the app

```bash
python app.py
```

Open **http://localhost:5000** in your browser.

---

## Application Routes

| Route | Access | Purpose |
|---|---|---|
| `/` | Public | Landing page |
| `/register` | Public | Create an account |
| `/login` | Public | Sign in |
| `/predict` | Login required | Enter details and get the eligibility result |
| `/logout` | Login required | Sign out |