# Crop Yield Prediction

A Flask web app for predicting crop yield from crop, season, state, year, area, rainfall, and production inputs.

## Project Structure

```text
crop_yield_app/
  app.py
  models/
    Crop_encoder.pkl
    Season_encoder.pkl
    State_encoder.pkl
    xgb_crop_model.pkl
  templates/
    input.html
    index.html
```

## Run

```bash
.venv/bin/python crop_yield_app/app.py
```

Then open:

```text
http://127.0.0.1:5502/
```

## Dependencies

The local `.venv` contains the packages needed to run the app:

- Flask
- NumPy
- scikit-learn
- XGBoost
- Joblib
