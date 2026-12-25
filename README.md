# Morocco car price prediction

Estimates the price of a used car in Morocco. The project covers the whole path: scraping ads from Avito.ma, cleaning them, comparing models, and serving the best one in a web app.

## Results

Scores on 9,192 cars the models had not seen. Errors are in thousands of dirhams (MAD).

| Model | R² | Mean error | RMSE |
|---|---|---|---|
| **LightGBM** (used in the app) | **0.895** | **13.6** | **22.0** |
| XGBoost | 0.890 | 14.0 | 22.5 |
| Gradient boosting | 0.889 | 14.1 | 22.6 |
| Random forest | 0.872 | 15.2 | 24.3 |
| CatBoost | 0.868 | 15.9 | 24.6 |

On average the estimate is about 13,600 MAD away from the advertised price. These are asking prices, not final sale prices.

## How it works

1. `Scrape.py` collects ads from Avito.ma into `avito_data.csv` (74,370 ads).
2. `EDA.ipynb` explores and cleans them into `avito_data_EDA.csv` (45,957 cars).
3. `Processing.ipynb` encodes the features, compares the models and saves the best one.
4. `model_test.ipynb` retrains and checks LightGBM on `train_selected.csv` and `test_selected.csv`.
5. `createdb.py` fills an SQLite database with the brands, models, cities and districts for the app's menus.
6. `app/` is the Django web app, with the trained model in `app/ml_assets/`.

## Run the web app

```bash
git clone https://github.com/ahassani-ml/morocco-car-price-prediction.git
cd morocco-car-price-prediction
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install django djangorestframework joblib lightgbm category_encoders scikit-learn pandas numpy
cd app
python manage.py runserver
```

Open http://127.0.0.1:8000 and fill in the form. If the saved model fails to load, the installed scikit-learn or LightGBM is probably too different from the version it was saved with.

### API

| Method | Path | Returns |
|---|---|---|
| GET | `/api/marques/` | Brands |
| GET | `/api/modeles_by_marque/<id>/` | Models of a brand |
| GET | `/api/villes/` | Cities |
| GET | `/api/secteurs_by_ville/<id>/` | Districts of a city |
| POST | `/api/predict/` | Estimated price in MAD |

## Run the notebooks

```bash
pip install jupyter matplotlib seaborn xgboost catboost eli5 requests beautifulsoup4
jupyter notebook
```

## Notes

- `FlaskApp/` is an earlier version of the web app and does not start as committed: `app.py` imports a `predict_bp` that `Predict_Controller.py` does not define. Use the Django app.
- `Scrape.py` relies on Avito's CSS class names and stops finding data when the site changes them. Respect the site's terms if you run it.
