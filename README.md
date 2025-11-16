****Pharmacy Claim Fraud Detection****

This project focuses on detecting fraud in pharmacy claim datasets using machine learning–based anomaly detection techniques. Pharmacy fraud can occur in various forms such as billing for medicines not dispensed, 
inflated costs, excessive refills, or falsified claims. Identifying such anomalies in large volumes of transactional health-care data is crucial for improving transparency, reducing financial loss, and supporting insurance providers.

This repository contains:
A complete Jupyter Notebook for building an anomaly detection model. A Streamlit dashboard for visualizing predictions and interacting with results Synthetic dataset generation for demonstration.

Preprocessing, feature engineering, and ML modeling pipeline using Isolation Forest


🚀 Features
✔ Synthetic Data Generation
Creates a realistic pharmacy claim dataset with fields such as:
>Claim ID
>Patient & provider info
>Drug details
>Quantity, refill counts, dosage
>Claim amount
>Claim date

✔ Preprocessing & Feature Engineering
>Handling missing values
>Encoding categorical variables
>Scaling numerical features
>Creating time-based and claim-based derived features

✔ Fraud Detection Model
The project uses **Isolation Forest**, a widely used unsupervised model for anomaly detection.
It learns normal patterns of claim behavior and assigns an anomaly score to each record.

✔ Evaluation & Visualization
>Distribution plots
>Feature impact
>Anomaly score visualization
>Fraud flag assignment

✔ Streamlit Dashboard
The dashboard.py file allows you to:
>Upload claim data
>Run it through the trained model
>Visualize anomalies in an interactive dashboard
>Run command:
  streamlit run dashboard.py

🧪 How to Run the Notebook
>Open the Jupyter Notebook:
>jupyter notebook AICOE_Pharmacy_claim_fraud_detection.ipynb


Run all cells to:

>Generate synthetic data
>Preprocess
>Train the anomaly detection model
>Save model + result CSV

🛠 Installation
>Install required dependencies:
>pip install -r requirements.txt


Typical libraries used include:

pandas
numpy
scikit-learn
matplotlib
seaborn
faker
streamlit
joblib


If faker is missing (your notebook error), install it via:
pip install faker

📊 Running the Dashboard
>After training the model in the notebook:
>streamlit run dashboard.py


The dashboard allows you to explore predictions and visualize anomalies intuitively.
📦 Model Output
The model produces:
fraud_score (anomaly score)
fraud_flag (1 = suspicious, 0 = normal)
Cleaned and transformed dataset for downstream analysis

📈 Use Cases
>Insurance companies detecting fraudulent claims
>Hospitals monitoring suspicious refill or dosage behavior
>Pharmacy chain claim audits
>Data science demonstration for anomaly detection systems
