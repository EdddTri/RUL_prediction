# ✈️ Aircraft Remaining Useful Life (RUL) Prediction – MLOps Project

This repository demonstrates an **end-to-end Machine Learning Operations (MLOps) pipeline** for predicting the **Remaining Useful Life (RUL)** of aircraft engines.  
It uses the **NASA C-MAPSS dataset**, processes it through multiple stages, trains a regression model, and deploys it as a **Flask web application** with Docker support.

---

## 📌 Project Objective

Aircraft engines undergo wear and tear with each operational cycle. Predicting their **Remaining Useful Life (RUL)** helps in **preventive maintenance**, reducing **unexpected failures**, and saving costs.  

This project:
- Automates the ML workflow: **data ingestion → preprocessing → training → evaluation → deployment**  
- Provides a web interface and REST API for predictions  
- Demonstrates **MLOps best practices** (reproducibility, artifacts, logging, containerization)  

---

## 🗂️ Project Structure

```bash
MLops-Project-main/
├── app.py                     # Flask web app for training & prediction
├── main.py                    # Pipeline entry point
├── Dockerfile                 # Containerization setup (with Gunicorn)
├── requirements.txt           # Python dependencies
│
├── config/
│   ├── config.yaml            # Config: paths, dataset URL, artifacts folders
│   ├── params.yaml            # Model hyperparameters (ElasticNet)
│   └── schema.yaml            # Schema validation: expected columns & types
│
├── src/
│   └── Project/
│       ├── components/        # Each pipeline step (ingestion, cleaning, etc.)
│       ├── pipeline/          # Orchestration logic for stages
│       └── utils/             # Helper functions (logging, file ops, etc.)
│
├── artifacts/                 # Generated datasets, models, metrics
│   ├── data_ingestion/
│   ├── data_cleaning/
│   ├── data_transformation/
│   ├── model_trainer/
│   └── model_evaluation/
│
└── templates/                 # HTML templates for the Flask UI
    └── index.html             # Web form for prediction
```
---
## ⚙️ Pipeline Overview

The workflow is divided into **six stages**, implemented as independent components:

### 1️⃣ Data Ingestion
- Downloads the **NASA C-MAPSS dataset** from the URL in `config/config.yaml`
- Extracts files into `artifacts/data_ingestion`

### 2️⃣ Data Cleaning
- Computes **RUL (Remaining Useful Life)** from the cycles
- Removes noisy or irrelevant sensor features
- Saves cleaned dataset into `artifacts/data_cleaning/train.csv`

### 3️⃣ Data Validation
- Ensures dataset matches `schema.yaml`
- Verifies presence of required columns, datatypes, and target column (`RUL`)

### 4️⃣ Data Transformation
- Splits data into **train** and **test** sets
- Applies **StandardScaler** for normalization
- Saves scaler (`scaler.joblib`) and transformed train/test datasets

### 5️⃣ Model Training
- Uses **ElasticNet Regressor** (linear regression with L1+L2 regularization)
- Parameters (`alpha`, `l1_ratio`) are configurable in `params.yaml`
- Saves trained model to `artifacts/model_trainer/model.joblib`

### 6️⃣ Model Evaluation
- Calculates metrics:
  - **MAE (Mean Absolute Error)**
  - **MSE (Mean Squared Error)**
  - **R² Score**
- Stores results in `artifacts/model_evaluation/metrics.json`
- Optionally logs results to **MLflow**

---

## 🛠️ Tech Stack

### Languages & Libraries
- Python
- Pandas
- NumPy
- scikit-learn
- joblib (for saving models)
- Flask (for deployment)

### MLOps Tools
- MLflow (optional tracking)
- Docker (containerization)

### Server
- Gunicorn (production-ready Flask serving)

---

## 🖥️ Setup & Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/EdddTri/RUL_prediction.git
cd MLops-Project-main
```
---
## 2️⃣ Create a Virtual Environment
```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
```
---
## 3️⃣ Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```
---
## 🚀 Running the Project

### Run Entire Pipeline
```bash
python main.py
```

This will:
- Download & clean the dataset  
- Train the ElasticNet model  
- Save artifacts (scaler, model, metrics)  

### Run Web Application
```bash
# Development mode
flask run -p 6060

# Production mode with Gunicorn
gunicorn --bind 0.0.0.0:6060 app:app
```

Open your browser at: http://localhost:6060

---

## 🐳 Running with Docker

### Build the Image
```bash
docker build -t aircraft-rul:latest .
```

### Run the Container
```bash
docker run --rm -p 6060:6060 aircraft-rul:latest
```

The app will be available at: http://localhost:6060

---

## 📊 Input Features

The cleaned dataset expects the following inputs (as per `schema.yaml`):

### Engine parameters
- `engine` (Engine ID)
- `cycle` (Current cycle number)
- `setting_1`, `setting_2` (Operational settings)

### Sensor values (examples)
- `LPC outlet temperature (°R)`
- `LPT outlet temperature (°R)`
- `Bypass-duct pressure (psia)`
- `HPC outlet pressure (psia)`
- `Physical core speed (rpm)`
- `HPC outlet Static pressure (psia)`
- `Ratio of fuel flow to Ps30 (pps/psia)`
- `Bypass Ratio`
- `Bleed Enthalpy`
- `High-pressure turbines Cool air flow`
- `Low-pressure turbines Cool air flow`

👉 The target variable is **RUL** (Remaining Useful Life, in cycles).

---

## 📈 Example API Call

You can use `curl` or Postman to test the `/predict` endpoint directly:

```bash
curl -X POST http://localhost:6060/predict \
  -H "Content-Type: application/json" \
  -d '{
        "engine": 1,
        "cycle": 150,
        "setting_1": 0.5,
        "setting_2": 0.2,
        "LPC outlet temperature (°R)": 550,
        "LPT outlet temperature (°R)": 1450,
        "Bypass-duct pressure (psia)": 8.5,
        "HPC outlet pressure (psia)": 45,
        "Physical core speed (rpm)": 9250,
        "HPC outlet Static pressure (psia)": 35,
        "Ratio of fuel flow to Ps30 (pps/psia)": 0.035,
        "Bypass Ratio": 5.2,
        "Bleed Enthalpy": 900,
        "High-pressure turbines Cool air flow": 0.002,
        "Low-pressure turbines Cool air flow": 0.001
      }'
```

### Response (example)
```json
{
  "predicted_RUL": 112.6
}
```

---

## 📂 Generated Artifacts

After running the pipeline, you’ll find:

- `artifacts/data_ingestion/` → Raw downloaded dataset  
- `artifacts/data_cleaning/train.csv` → Cleaned dataset with RUL  
- `artifacts/data_transformation/` → Scaled train/test splits & scaler object  
- `artifacts/model_trainer/model.joblib` → Trained ElasticNet model  
- `artifacts/model_evaluation/metrics.json` → Evaluation metrics (MAE, MSE, R²)  

---

## 📌 Future Improvements
- Replace ElasticNet with deep learning models (LSTM/GRU) for sequential data  
- Try tree-based models (XGBoost, LightGBM) for better accuracy  
- Automate CI/CD with GitHub Actions  
- Add real-time data streaming pipeline




