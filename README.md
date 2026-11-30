# Rain Prediction in Melbourne

Predicts whether it will rain today in Melbourne from past weather data, using scikit-learn pipelines and GridSearchCV.

- **Data:** weatherAUS (Melbourne, MelbourneAirport, Watsonia), 7,557 rows after cleaning.
- **Models:** Random Forest (0.84 accuracy) and Logistic Regression (0.83 accuracy); both detect about 51% of rainy days.
- **Top feature:** `Humidity3pm`.
- **Main limitation:** class imbalance (about 76% of days are dry).

**Requirements:** Python 3, numpy, pandas, matplotlib, seaborn, scikit-learn.
