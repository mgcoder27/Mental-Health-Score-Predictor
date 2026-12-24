# Mental Health Score Predictor

A FastAPI web application that estimates a student mental health score from reported social media use, study habits, sleep, physical activity, and stress. The score is informational only and is not a clinical assessment.

## Live application

https://mental-health-score-predictor-sk4n.onrender.com

The homepage serves the web interface. `/app` is an alternate UI route, and `/greet` returns a short greeting.

## Run locally

Install the dependencies and start the API server:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```

Open http://127.0.0.1:8000 in a browser.

## Prediction API

`POST /predict` accepts JSON with student profile and habit fields:

```json
{
  "age": 21,
  "gender": "Female",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Education",
  "avg_daily_usage_hours": 4.0,
  "daily_unlocks": 60,
  "study_hours": 3.0,
  "physical_activity_hours": 1.0,
  "sleep_hours_per_night": 7.0,
  "stress_level": "Medium"
}
```

The response contains `predicted_mental_health_score`, a numeric score from the trained model.

## Deployment

Render is configured through [`render.yaml`](./render.yaml). It installs `requirements.txt` and starts the FastAPI app with Uvicorn. The model file, `Mental_Health_Model.pkl`, must remain available alongside `main.py`; the pinned scikit-learn version is needed to load it.
