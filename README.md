<<<<<<< HEAD
# Mental Health Score Predictor

A machine-learning web application that estimates a mental health score (0–10) from self-reported demographic, academic, social-media-use, lifestyle, and stress information.

> **Important:** This project is for educational and informational purposes only. Its output is a model prediction, not a clinical assessment, diagnosis, or substitute for professional mental-health care.

## Features

- Web form for collecting student profile and habit information.
- FastAPI backend that validates input and serves predictions.
- Pre-trained scikit-learn regression pipeline loaded from a Joblib file.
- Frontend built with HTML, CSS, and vanilla JavaScript.
- Result display with a score gauge and descriptive score bands.
- Jupyter notebook for exploratory data analysis, preprocessing, model training, and evaluation.

## Tech Stack

- **Backend:** Python, FastAPI, Pydantic, Uvicorn
- **Machine learning:** pandas, scikit-learn, Joblib
- **Frontend:** HTML, CSS, JavaScript
- **Exploration:** Jupyter Notebook, NumPy, Matplotlib, Seaborn

## Project Structure

```text
mental-health-score-predictor/
├── data/
│   └── Student Social Media And Mental Health Impact.csv
├── model/
│   └── Mental_Health_Model.pkl
├── notebooks/
│   └── main.ipynb
├── index.html
├── main.py
├── script.js
├── style.css
├── requirements.txt
├── README.md
└── .gitignore
```

## Requirements

- Python 3.10 or later (use a Python version compatible with the installed scikit-learn model artifact).
- pip
- A modern web browser

The API requires FastAPI, Uvicorn, pandas, scikit-learn, and Joblib. The notebook additionally uses Jupyter, NumPy, Matplotlib, and Seaborn.

## Setup and Run

Run the following commands from the project root.

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd mental-health-score-predictor
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**

```bat
python -m venv .venv
.venv\Scripts\activate.bat
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If the existing `requirements.txt` contains a full environment export rather than the application's direct dependencies, replace it with a small, UTF-8 encoded dependency list before installing. The direct runtime dependencies are:

```text
fastapi
uvicorn
pandas
scikit-learn
joblib
```

For notebook work, also install:

```bash
pip install jupyter numpy matplotlib seaborn
```

### 4. Start the API

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The backend will be available at:

- API root: http://127.0.0.1:8000/
- Interactive API documentation: http://127.0.0.1:8000/docs

The API loads `model/Mental_Health_Model.pkl` when `main.py` starts. Keep that file in the expected location.

### 5. Start the frontend

Open a **second terminal**, change to the project root, and run:

```bash
python -m http.server 5500
```

Then open http://127.0.0.1:5500 in your browser.

The frontend JavaScript sends prediction requests to `http://127.0.0.1:8000`. Keep the API running while using the web form. Opening `index.html` directly may work in some browsers, but serving it over HTTP is more reliable.

## How It Works

1. A user enters age, gender, country, academic level, most-used platform, primary purpose of use, daily usage hours, daily phone unlocks, study hours, physical activity, sleep duration, and perceived stress level.
2. The frontend performs basic validation and sends the values as JSON to `POST /predict`.
3. FastAPI validates the request using the `StudentData` Pydantic model.
4. The backend groups countries not included in its predefined country list as `Other`.
5. The pre-trained model predicts `Mental_Health_Score`.
6. The API returns the value in the `predicted_mental_health_score` field, and the frontend displays it.

### Prediction API

**Endpoint:** `POST /predict`

Example request:

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Education",
  "avg_daily_usage_hours": 4.5,
  "daily_unlocks": 60,
  "study_hours": 5,
  "physical_activity_hours": 1,
  "sleep_hours_per_night": 7,
  "stress_level": "Medium"
}
```

Example response shape:

```json
{
  "predicted_mental_health_score": 6.25
}
```

The numeric response above is illustrative; actual predictions depend on the model and submitted values.

## Model Development

The notebook documents the model-development workflow, including:

- Exploratory data analysis and visualizations.
- Feature preparation and train/test split.
- Log transformation and standardization for selected numeric features.
- Ordinal encoding for stress level.
- One-hot encoding for nominal categorical features.
- Comparison of Linear Regression and Random Forest regression.
- Randomized hyperparameter search and evaluation using R², MAE, and RMSE.
- Saving the fitted model with Joblib.

The API loads the serialized model artifact; it does not retrain the model when the server starts.

## Dataset

The repository includes `data/Student Social Media And Mental Health Impact.csv`, which contains 5,000 records and the following fields:

- Age, Gender, Country, Academic_Level
- Most_Used_Platform, Purpose_Of_Use
- Avg_Daily_Usage_Hours, Daily_Unlocks, Study_Hours
- Physical_Activity_Hours, Sleep_Hours_Per_Night
- Stress_Level, Mental_Health_Score

Check the dataset's original source and license before redistributing it. No source or license details are documented in the project files reviewed.

## Limitations and Notes

- This is a predictive machine-learning demonstration, not a validated mental-health screening tool.
- A prediction may be inaccurate or biased and should not be used to make clinical, educational, or other high-impact decisions about an individual.
- The model artifact must remain compatible with the installed scikit-learn and Python versions. Loading a Joblib/pickle model created with a different library version can produce warnings or fail.
- The frontend currently targets `http://127.0.0.1:8000`; change `API_BASE` in `script.js` if the backend is hosted elsewhere.
- The backend currently allows requests from all origins through wildcard CORS. Restrict allowed origins before deploying publicly.
- The repository's model file is a required runtime artifact. Do not remove it unless you provide a replacement and update the loading path.
=======
# mental-health-score-predictor
>>>>>>> 39d22f5a950e3f5d168ff3dc52fcf3dc5dc42a7b
