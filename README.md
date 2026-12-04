# SmartEST — Bengaluru House Price Estimator

SmartEST is a Django web app that uses machine learning to estimate a home's price in Bengaluru. Enter the location, total area in square feet, number of bedrooms (BHK), and number of bathrooms to get an estimate in Indian rupees, displayed in lakhs.

## Why I built SmartEST

I built SmartEST to give people a starting point for comparing homes in Bengaluru. Similar-sized homes can be priced differently across neighborhoods, and working through individual listings takes time. SmartEST uses patterns in historical housing data to turn a few property details into an estimate. Building it also gave me a way to connect a machine learning model to a web app people can use.

## How the model works

The saved model is a scikit-learn linear regression. It learns a starting value and a weight for each feature. For example, the square-footage weight tells the model how its estimate changes as area increases while the other inputs stay fixed. The location is one-hot encoded, which means the selected neighborhood's column is set to 1 and the other location columns are set to 0.

1. Django takes the total square footage, bathroom count, BHK, and selected location from the prediction form.
2. The prediction view builds a NumPy feature vector in the order defined by the saved column list, `estimator/ml/columns.pkl`.
3. The saved model, `estimator/ml/model.pkl`, predicts the price. The view rounds the estimate to two decimal places and returns it as JSON in lakhs.

See the [Django prediction view](estimator/views.py) for the request and response code.

## How I built it

1. **Prepare the data.** The [training notebook](estimator/ml/Bengaluru_House_Price_Prediction.ipynb) uses the included [Bengaluru housing CSV](estimator/ml/Bengaluru_House_Data.csv). It extracts the bedroom count from values such as `2 BHK`, converts square-footage ranges to their midpoint, and groups locations with ten or fewer records under `other`.
2. **Train and evaluate.** The notebook one-hot encodes locations, uses price as the target, and splits the data into 80% for training and 20% for testing. It fits linear regression, then calculates R² and mean squared error on the test split.
3. **Serve predictions.** Django loads the checked-in model and column list and serves predictions through the estimator form. Running the web app uses those saved files. The notebook documents the training approach, and regenerating the web app's artifacts requires exporting both the model and its matching feature list in the order the view expects.

The estimate reflects patterns in the dataset and the four inputs. Factors such as property condition, amenities, and recent market changes can affect the actual price.

## Run locally

You need Git and Python. Run these commands from a macOS or Linux terminal:

```bash
git clone https://github.com/AvinashYadav121/smartest.git
cd smartest
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Create a local `.env` file next to `manage.py`. Replace the example secret with a local development secret.

```dotenv
SECRET_KEY=replace-with-a-local-development-secret
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
```

From the repository root, run:

```bash
python manage.py migrate
python manage.py runserver
```

Open [the local homepage](http://127.0.0.1:8000/), register and sign in, then open [the estimator](http://127.0.0.1:8000/predict/) and select a location from the form.
