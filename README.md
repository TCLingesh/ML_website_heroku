# Multiple Disease Prediction System (Heroku Deployment)

A Heroku-ready Streamlit web application for predicting **Diabetes**, **Heart Disease**, and **Parkinson's Disease** using pre-trained machine learning models serialized with `pickle`[cite: 2].

## Features

- **Interactive Sidebar Navigation (`streamlit-option-menu`)**: Switch between three diagnostic modules:
  - **Diabetes Prediction** (`diabetes_model_deploy.sav`) — Uses a trained classifier and feature scaler across 8 clinical parameters (`Pregnancies`, `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`, `DiabetesPedigreeFunction`, `Age`).
  - **Heart Disease Prediction** (`heart_model.sav`) — Uses a trained classifier across 13 cardiac and clinical attributes (`age`, `sex`, `cp`, `trestbps`, `chol`, `fbs`, `restecg`, `thalach`, `exang`, `oldpeak`, `slope`, `ca`, `thal`).
  - **Parkinson's Disease Prediction** (`parkinsons_model.sav`) — Uses a trained classifier and feature scaler across 22 biomedical voice measurements (`MDVP:Fo(Hz)`, `MDVP:Fhi(Hz)`, `MDVP:Flo(Hz)`, jitter, shimmer, `NHR`, `HNR`, `RPDE`, `DFA`, `spread1`, `spread2`, `D2`, `PPE`).

## Project Structure

```text
ML_website_heroku/
├── Procfile                    # Heroku process declaration to launch Streamlit
├── setup.sh                    # Shell script configuring Streamlit server settings for Heroku
├── runtime.txt                 # Specifies the Python runtime version for Heroku
├── requirements.txt            # Python package dependencies
├── multiple_disease_predict.py # Main Streamlit application script
├── diabetes_model_deploy.sav   # Serialized diabetes model and scaler
├── heart_model.sav             # Serialized heart disease model
└── parkinsons_model.sav        # Serialized Parkinson's disease model and scaler
```
[cite: 2]

## Local Setup & Usage

1. **Clone the repository**
   ```bash
   git clone [https://github.com/TCLingesh/ML_website_heroku.git](https://github.com/TCLingesh/ML_website_heroku.git)
   cd ML_website_heroku
   ```
  [cite: 2]

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
  [cite: 2]

3. **Run the Streamlit app locally**
   ```bash
   streamlit run multiple_disease_predict.py
   ```
  [cite: 2]

## Heroku Deployment

This repository includes `Procfile`, `setup.sh`, and `runtime.txt` configured for Heroku deployment[cite: 2]:

1. Log in to the Heroku CLI and create a new app:
   ```bash
   heroku login
   heroku create your-app-name
   ```
2. Push the repository to Heroku:
   ```bash
   git push heroku main
   ```
  [cite: 2]
3. Open the deployed web app:
   ```bash
   heroku open
   ```

## Disclaimer

This application is built for educational and demonstration purposes only and should **not** be used as a substitute for professional medical diagnosis or clinical advice.
