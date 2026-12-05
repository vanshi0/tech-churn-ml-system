# Tech Churn ML System


This project is a mini production ML system for **Customer Churn Prediction**.

I selected Option A (Customer Churn) because the dataset is well-known and has class imbalance, which allowed me to practice cost-sensitive learning and proper evaluation metrics.

---

## What this system does

- Leak-free preprocessing (transformers fitted only on train data)
- Baseline Logistic Regression + LightGBM model
- Model and preprocessor saved using joblib
- FastAPI service for online prediction (`/health` and `/predict`)
- Batch scoring script
- Latency and throughput benchmarking
- Basic drift monitoring plan

---

## How to run

```bash
# Clone the repo
git clone https://github.com/vanshi0/tech-churn-ml-system.git
cd tech-churn-ml-system

# Install dependencies
python -m venv .venv
source .venv/bin/activate   # on Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Train the model
cd src
python train.py
python evaluate.py

# Start the API
cd ../serving
uvicorn app:app --host 0.0.0.0 --port 8000
```

### Test the API

```bash
# Health check
curl http://localhost:8000/health

# Sample prediction
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "7590-VHVEG",
    "features": {
      "gender": "Female",
      "SeniorCitizen": 0,
      "Partner": "Yes",
      "Dependents": "No",
      "tenure": 1,
      "PhoneService": "No",
      "MultipleLines": "No phone service",
      "InternetService": "DSL",
      "OnlineSecurity": "No",
      "OnlineBackup": "Yes",
      "DeviceProtection": "No",
      "TechSupport": "No",
      "StreamingTV": "No",
      "StreamingMovies": "No",
      "Contract": "Month-to-month",
      "PaperlessBilling": "Yes",
      "PaymentMethod": "Electronic check",
      "MonthlyCharges": 29.85,
      "TotalCharges": 29.85
    }
  }'
```

### Batch scoring

```bash
python predict_batch.py --input ../data/telco_churn.csv --output ../artifacts/batch_scores.csv
```

### Benchmarking

```bash
python benchmark.py --mode both
```

---

## Project Structure

```
tech-churn-ml-system/
├── README.md
├── requirements.txt
├── data/
│   └── telco_churn.csv
├── artifacts/               # saved models and results
├── src/
│   ├── data_pipeline.py     # data loading and leak-free split
│   ├── train.py             # training baseline + LightGBM
│   └── evaluate.py          # evaluation metrics
├── serving/
│   ├── app.py               # FastAPI application
│   ├── schemas.py           # Pydantic schemas
│   ├── predict_batch.py     # batch prediction script
│   └── benchmark.py         # latency / throughput tests
└── tests/
    └── test_schemas.py
```

---

## Main Design Choices

- Used **stratified split** to keep the same churn ratio in train/val/test
- All preprocessing (imputer, scaler, one-hot encoder) is fitted **only on training data**
- Used `scale_pos_weight` in LightGBM instead of oversampling
- Primary metric is **PR-AUC** because the dataset is imbalanced
- Threshold was tuned on validation set
- FastAPI has basic fallback if model loading fails

---

## Notes

Developed as part of the BITS Pilani WILP ML Model Engineering course assignment.
Dataset used: IBM Telco Customer Churn (publicly available).
