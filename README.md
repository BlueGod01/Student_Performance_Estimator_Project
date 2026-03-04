# Student Performance Indicator - MLOps Project

## Overview
This is an end-to-end Machine Learning Operations (MLOps) project designed to analyze and predict student performance (specifically, their math score) based on various personal and socio-economic variables. The project follows a modular and scalable structure, from data ingestion to predictive modeling, and is deployed via a web application using Flask.

### Key Predictor Variables:
- **Gender**
- **Race/Ethnicity**
- **Parental Level of Education**
- **Lunch** (Standard or Free/Reduced)
- **Test Preparation Course**
- **Reading Score**
- **Writing Score**

---

## Technical Architecture & Pipeline
The application follows a standard supervised regression pipeline broken down into reusable and manageable components:

1. **Data Ingestion (`src/components/data_ingestion.py`)**:
   - Reads the raw dataset from a CSV file.
   - Performs a train-test split on the dataset.
   - Outputs intermediate generated files (`train.csv`, `test.csv`, and `data.csv`) into the `artifacts/` folder.

2. **Data Transformation (`src/components/data_transformation.py`)**:
   - Imputes missing numerical values with the median and standardizes the features using `StandardScaler`.
   - Imputes missing categorical values with the mode, applies One-Hot Encoding, and then scales them.
   - Combines preprocessing into a custom preprocessor object, which is serialized and stored as `preprocessor.pkl`.

3. **Model Trainer (`src/components/model_trainer.py`)**:
   - Accepts the transformed data and feeds it into various regression algorithms: *Random Forest, Decision Tree, Gradient Boosting, Linear Regression, XGBRegressor, CatBoostRegressor, and AdaBoostRegressor*.
   - Evaluates the models based on the $R^2$ score after intensive hyperparameter tuning.
   - Saves the best-performing model out of the batch as `model.pkl`.

4. **Prediction Pipeline (`src/pipeline/predict_pipeline.py`)**:
   - Takes inputs from the user interface.
   - Re-loads the saved `preprocessor.pkl` to transform the new datapoint identically to the training logic.
   - Uses the saved `model.pkl` to compute the prediction and returns it to the Flask application.

---

## Tech Stack
- **Programming Language**: Python 3.8+
- **Machine Learning**: `scikit-learn`, `catboost`, `xgboost`
- **Data Manipulation & Analysis**: `pandas`, `numpy`
- **Visualization**: `matplotlib`, `seaborn`
- **Application Framework**: Flask frontend app routing.

---

## Project Structure

```text
Student-Performance-Prediction/
│
├── artifacts/                  # Auto-generated pipeline outputs
│   ├── data.csv
│   ├── model.pkl
│   ├── preprocessor.pkl
│   ├── test.csv
│   └── train.csv
│
├── notebook/                   # Jupyter notebooks meant for research and EDA
│   ├── data/
│   │   └── stud.csv
│   ├── 1 . EDA STUDENT PERFORMANCE .ipynb
│   └── 2. MODEL TRAINING.ipynb
│
├── src/                        # ML Pipeline Core Sources Structure
│   ├── components/
│   │   ├── __init__.py
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   ├── pipeline/
│   │   ├── __init__.py
│   │   ├── predict_pipeline.py     
│   │   └── train_pipeline.py       # Meant for initiating the retraining process
│   ├── __init__.py
│   ├── exception.py              # Custom project Exception Handler
│   ├── logger.py                 # Core Logger mapping
│   └── utils.py                  # Picklable object manipulators + utility scripts
│
├── templates/                  # Frontend HTMLs
│   ├── home.html               
│   └── index.html              
│
├── .gitignore
├── app.py                      # Core Python Web Application File
├── requirements.txt            # Dependency definitions
└── setup.py                    # Metadata to make 'src' a package
```

---

## Setup & Installation

Follow these steps to configure the project locally:

1. **Clone the repository**:
    ```bash
    git clone <your-repository-url>
    cd mlproject-main
    ```

2. **Create a Virtual Environment** (Highly Recommended):
    ```bash
    # Using conda
    conda create -n mlproject python=3.8 -y
    conda activate mlproject
    
    # Or using venv
    python -m venv venv
    # On Windows:
    .\venv\Scripts\activate
    # On macOS/Linux:
    source venv/bin/activate
    ```

3. **Install Dependencies**:
    The `-e .` mapping in `requirements.txt` will automatically run `setup.py` and install `src` as a local package.
    ```bash
    pip install -r requirements.txt
    ```

---

## Usage Instruction

1. **Start the Flask Server**:
    Execute the core application routing file.
    ```bash
    python app.py
    ```

2. **Access the Application**:
    Open your web browser and navigate to the application interface:
    ```
    http://0.0.0.0:5000/
    # or http://127.0.0.1:5000/predictdata
    ```

3. **Predict Data**:
    - Enter the requisite parameters in the HTML form.
    - Click **"Predict"** or the submit button to view the predicted Math Score!