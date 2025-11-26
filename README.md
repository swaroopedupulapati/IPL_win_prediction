# 🏏 IPL Win Predictor (Machine Learning & Flask)

> This project utilizes a machine learning model to predict the **winning probability** of the batting team during the second innings of an IPL (Indian Premier League) match. The system uses real-time match metrics (score, balls remaining, current run rate, etc.) to deliver predictions via a **Flask** web application.

## ✨ Features

  * **Real-Time Prediction:** Calculates the winning probability for the batting team at any point in the second innings.
  * **Feature Engineering:** Computes crucial in-game metrics like **Current Run Rate (CRR)** and **Required Run Rate (RRR)** dynamically.
  * **Random Forest Classifier:** A robust ensemble model is used to handle the complexity and non-linearity of cricket match outcomes.
  * **Scikit-learn Pipelines:** Uses a `ColumnTransformer` and a `Pipeline` to handle categorical feature encoding and model training seamlessly.
  * **Web Deployment:** A **Flask** app provides a user-friendly interface for inputting match status and receiving predictions.

## ⚙️ Technology Stack

| Category | Tool / Library | Purpose |
| :--- | :--- | :--- |
| **Machine Learning** | `scikit-learn` (`RandomForestClassifier`, `Pipeline`, `ColumnTransformer`) | Model training, preprocessing, and prediction. |
| **Data Handling** | `pandas`, `numpy` | Data manipulation, loading the dataset, and structuring input data. |
| **Model Persistence** | `pickle` | Serializes and loads the trained ML pipeline (`ra_pipe.pkl`). |
| **Web Framework** | `Flask` | Serves the web application and handles the prediction API. |
| **Frontend** | `HTML` (via `index.html`, `result.html`) | User interface for input and displaying results. |

-----

## 💻 Getting Started

### Prerequisites

You must have **Python 3.x** installed.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [YOUR_REPOSITORY_URL]
    cd ipl-win-predictor
    ```
2.  **Install the required libraries:**
    ```bash
    pip install pandas numpy scikit-learn Flask
    ```

### Data Setup

  * **Dataset File:** Ensure your training data is available as a CSV file named **`dataset.csv`** in the project root. This dataset must contain columns for **batting team**, **bowling team**, **city**, and the necessary in-game metrics (including the target variable, which should be the final outcome—win/loss—encoded, typically as 1/0).

-----

## 🧠 Training & Model Pipeline (`model.py`)

The training script establishes a robust pipeline to preprocess data and train the classifier:

### 1\. Data Preparation

  * **Input Features ($X$):** Includes categorical variables like `batting_team`, `bowling_team`, and `city`, along with numerical match metrics.
  * **Target Variable ($Y$):** Represents the outcome (Win or Loss).
  * **Split:** Data is split into 75% training and 25% testing sets.

### 2\. Preprocessing Pipeline

The heart of the preprocessing is the `ColumnTransformer`:

  * **Categorical Encoding:** Applies **`OneHotEncoder`** to `batting_team`, `bowling_team`, and `city`. `drop='first'` is used to avoid multicollinearity.
  * **Passthrough:** All remaining numerical columns (runs left, balls left, etc.) are passed directly to the model.

### 3\. Model Training

  * A **Random Forest Classifier** is trained using the processed features.
  * The entire pipeline (`trf` + `RandomForestClassifier`) is saved as **`ra_pipe.pkl`** using `pickle`.

To train the model and generate the required file, run:

```bash
python model.py
```

-----

## 🌐 Web Deployment (`app.py`)

The Flask app provides the interface for prediction.

### Execution Flow

1.  **Input:** The user provides the current match status (teams, city, target, current score, balls left, wickets lost) via the web form (`index.html`).
2.  **Feature Calculation:** The `predict` route dynamically calculates:
      * `runs_left`
      * `wickets_remaining`
      * `overs_completed`
      * **Current Run Rate (CRR):** $CRR = \frac{Score}{Overs \ Completed}$
      * **Required Run Rate (RRR):** $RRR = \frac{Runs \ Left}{Balls \ Left / 6}$
3.  **Prediction:** The live data (including the calculated metrics) is framed into a pandas DataFrame and fed into the loaded **`ra_pipe.pkl`** pipeline.
4.  **Output:** The model uses `predict_proba` to return the winning and losing probabilities, which are displayed on the `result.html` page.

### Running the App

1.  Ensure **`ra_pipe.pkl`** is present in the root directory.
2.  Run the Flask application:
    ```bash
    python app.py
    ```
3.  Access the predictor at the local host URL (typically `http://127.0.0.1:5000/`).

-----

## 🤝 Contribution

Feel free to fork the repository and contribute improvements, such as:

  * Adding feature scaling for numerical columns within the pipeline.
  * Integrating hyperparameter tuning for the Random Forest model.
  * Enhancing the web interface with charts or real-time updates.
