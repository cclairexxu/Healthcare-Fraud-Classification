# Predicting Healthcare Insurance Fraud

## Description
Compared four classification models on 18,764 healthcare insurance claims from the Kaggle Healthcare Fraud Detection Dataset to predict whether a claim is fraudulent. With all variables, Logistic Regression performed best and caught 195 of 325 fraud claims in the test set. Every model was then rerun without `Claim_Status` and `Approved_Amount`, which may not be known when a claim is first submitted, and recall on fraud dropped for all four. Built in Python with scikit-learn.

The project also includes an interactive Streamlit app where users enter claim information and get a fraud prediction with an estimated probability, along with a bar chart of the five most important variables. The app uses a Decision Tree trained without `Claim_Status` and `Approved_Amount`, since those may not be known when a claim is first submitted. It is not intended for real fraud detection.

## Live Application

- [Healthcare Fraud Detection App](https://healthcare-fraud-app-dh3n7btbauxu9ehklczy8s.streamlit.app/) – Explore the healthcare fraud detection analysis through the live Streamlit app.

## Files
- [healthcare_fraud_main_code.ipynb](healthcare_fraud_main_code.ipynb) – Jupyter notebook with the main code for the analysis and the results.

- [app.py](app.py) – Python code that runs the Streamlit app. Requires the dataset and requirements.txt below.

- [healthcare_fraud_detection.csv](healthcare_fraud_detection.csv) – Dataset from the [Healthcare Fraud Detection Dataset on Kaggle](https://www.kaggle.com/datasets/esseasd/healthcare-fraud-detection-dataset), with 18,764 claims and 20 variables.

- [healthcare_fraud_qr.png](healthcare_fraud_qr.png) — QR code that opens the Streamlit app.

## Additional Files
- [requirements.txt](requirements.txt) — Python packages the app needs. Install them with `pip install -r requirements.txt`, then run `streamlit run app.py`.
