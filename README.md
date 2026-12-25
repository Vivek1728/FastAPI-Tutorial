# Patient Management System API

A REST API built with **FastAPI** and **Pydantic** to manage patient records stored in a JSON file. BMI and a health verdict are calculated automatically from height and weight.

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/about` | About the API |
| GET | `/view` | View all patients |
| GET | `/patient/{patient_id}` | View one patient |
| GET | `/sort?sort_by=bmi&order_by=desc` | Sort patients by `height`, `weight` or `bmi` |
| POST | `/create` | Add a new patient |
| PUT | `/edit/{patient_id}` | Update a patient (partial updates allowed) |
| DELETE | `/delete/{patient_id}` | Delete a patient |

Interactive docs: `/docs` (Swagger UI) and `/redoc`.

## Run locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Then open http://127.0.0.1:8000/docs

## Deploy on Render

This repo includes a `render.yaml`. On [Render](https://render.com), choose **New → Blueprint**, connect this repository, and deploy.

> Note: on Render's free tier the filesystem is temporary, so changes written to `patients.json` are reset whenever the service restarts or redeploys.

## Tech stack
- FastAPI
- Pydantic v2
- Uvicorn
