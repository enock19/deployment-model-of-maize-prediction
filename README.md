# Maize Land Suitability Prediction

A Django web application that predicts whether a piece of land is suitable for maize cultivation. It uses a trained Random Forest classifier and saves each prediction to a SQLite database.

## Features

- Submit soil and weather measurements through a web form.
- Predict maize cultivation suitability as suitable or unsuitable.
- Store prediction inputs and results in the database.
- View previous predictions in a table.
- Download prediction history as an Excel file.

## Prediction Inputs

| Input | Unit or range used by the form |
|---|---|
| Nitrogen | 0-140 grams |
| Phosphorus | 0-145 grams |
| Potassium | 0-205 grams |
| Temperature | Celsius degrees (0 or higher) |
| Humidity | grams per cubic meter (0 or higher) |
| pH | 0-14 |
| Rainfall | millimeters (0 or higher) |

The result is returned as a binary prediction:

- `1`: The land is suitable for maize cultivation.
- `0`: The land is not suitable for maize cultivation.

## Technology Stack

- Python
- Django
- scikit-learn
- Random Forest classifier
- Joblib
- Pandas
- OpenPyXL
- SQLite
- Bootstrap

## Project Structure

```text
deployment-model-of-maize-prediction/
├── maize/                 # Django project settings and URL configuration
├── myapp/                 # Prediction views, model, migrations, and routes
├── saved_model/           # Saved Random Forest model
│   └── ml_model.joblib
├── template/              # HTML templates
├── db.sqlite3             # SQLite database
└── manage.py              # Django management utility
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- `pip`
- `venv` (recommended)

### Installation

```bash
git clone https://github.com/enock19/deployment-model-of-maize-prediction.git
cd deployment-model-of-maize-prediction

python -m venv .venv
source .venv/bin/activate

python -m pip install django==4.2.4 pandas scikit-learn joblib openpyxl
python manage.py migrate
python manage.py runserver
```

On Windows, activate the virtual environment with:

```bash
.venv\Scripts\activate
```

Open `http://127.0.0.1:8000/` in a browser.

## Using the Application

1. Enter nitrogen, phosphorus, potassium, temperature, humidity, pH, and rainfall values.
2. Submit the form to generate a prediction.
3. Open **View all prediction** to review saved predictions.
4. Select **Download Excel** to export the prediction history.

## Routes

| Route | Description |
|---|---|
| `/` | Prediction form and prediction submission |
| `/record/database.html` | Saved prediction history |
| `/download/excel` | Download prediction history as an Excel file |
| `/admin/` | Django administration |

## Development

Run Django's system checks:

```bash
python manage.py check
```

Run migrations after changing database models:

```bash
python manage.py makemigrations
python manage.py migrate
```

## Notes

- The application is configured for local development with Django debug mode enabled.
- Before deploying publicly, set a secure `SECRET_KEY`, restrict `ALLOWED_HOSTS`, and disable `DEBUG`.
- Predictions should be used as a decision-support tool and not as the sole basis for agricultural decisions.
