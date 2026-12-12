# TMDB Movie Analytics & Revenue Prediction

## 1. Project Overview

This project is an end-to-end data mining and storage
system developed for the course Introduction to Data
Mining and Storage.

The project explores historical movie data, investigates
relationships between movie characteristics and financial
performance, and develops machine learning models to
predict movie revenue.

The final product is an interactive Streamlit dashboard
that combines database records, exploratory data analysis,
financial statistics and machine learning predictions.

## 2. Project Objectives

- Collect and investigate real-world movie data.
- Clean and transform raw data using Python and pandas.
- Design a relational database using DuckDB.
- Perform SQL-based data analysis.
- Explore movie characteristics and financial trends.
- Develop regression models for revenue prediction.
- Compare machine learning models against a baseline.
- Present the results through an interactive dashboard.

## 3. Research Questions

1. What is the relationship between movie budget and revenue?
2. How does financial performance differ across movie genres?
3. How are audience ratings associated with movie revenue?
4. Can machine learning models predict movie revenue more
   accurately than a simple baseline model?

## 4. Dataset

**Dataset:** TMDB 5000 Movie Dataset

**Source:** Kaggle

https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata

The original dataset contains two CSV files:

| File | Records | Columns |
|---|---:|---:|
| tmdb_5000_movies.csv | 4,803 | 20 |
| tmdb_5000_credits.csv | 4,803 | 4 |

The movies dataset contains information about budgets,
revenue, genres, release dates, ratings and other movie
characteristics.

The credits dataset contains information about movie
cast and crew.

The two datasets are connected through movie identifiers.

## 5. Technologies

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| pandas | Data cleaning and transformation |
| NumPy | Numerical operations |
| DuckDB | Relational database |
| SQL | Database queries and analysis |
| DBeaver | Database inspection |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis |
| Scikit-learn | Machine learning |
| Joblib | Model serialization |
| Plotly | Interactive visualization |
| Streamlit | Dashboard development |
| Jupyter Notebook | Development environment |

## 6. Project Architecture

```text
Raw CSV Files
      |
      v
Data Exploration
      |
      v
Data Cleaning and Feature Engineering
      |
      v
Processed Data
      |
      v
DuckDB Database
      |
      +-------------------+
      |                   |
      v                   v
SQL Analysis       Exploratory Analysis
      |                   |
      +-------------------+
                |
                v
        Machine Learning
                |
                v
        Streamlit Dashboard
```

## 7. Project Structure

```text
TMDB-Movie-Analytics/
|
|-- data/
|   |-- raw/
|   |-- processed/
|
|-- database/
|   |-- movies.duckdb
|
|-- notebooks/
|   |-- 01_data_exploration.ipynb
|   |-- 02_data_cleaning.ipynb
|   |-- 03_database_creation.ipynb
|   |-- 04_eda.ipynb
|   |-- 05_machine_learning.ipynb
|
|-- models/
|   |-- baseline_model.pkl
|   |-- linear_regression_model.pkl
|   |-- random_forest_model.pkl
|   |-- tuned_random_forest_model.pkl
|   |-- revenue_model.pkl
|   |-- feature_columns.pkl
|   |-- model_metadata.json
|
|-- reports/
|   |-- figures/
|   |-- sql_results/
|   |-- eda_results/
|   |-- ml_results/
|   |-- schema.png
|
|-- sql/
|   |-- schema.sql
|   |-- queries.sql
|
|-- app.py
|-- requirements.txt
|-- README.md
|-- AI_LOG.md
|-- .gitignore
```

## 8. Data Cleaning

The following data preparation operations were performed:

- Inspection of dataset dimensions and data types.
- Identification of missing values.
- Duplicate record and identifier validation.
- Conversion of numeric columns.
- Treatment of invalid financial and runtime values.
- Conversion of release dates.
- Extraction of release year and release month.
- Parsing of JSON-formatted columns.
- Extraction of genres, directors and cast information.
- Merging movie and credits datasets.
- Feature engineering.
- Validation of primary and foreign keys.
- Export of cleaned datasets.

Zero budget and revenue values were treated as missing
financial information rather than confirmed zero-dollar
budgets or revenue.

Potential outliers were investigated but were not
automatically removed.

## 9. Database Design

The project uses DuckDB as its relational database.

The database contains three tables:

### movies

Stores movie characteristics, financial information,
release dates, ratings and extracted metadata.

Primary key: movie_id

### genres

Stores unique genre identifiers and genre names.

Primary key: genre_id

### movie_genres

Represents the many-to-many relationship between
movies and genres.

Composite primary key: movie_id, genre_id

Foreign keys:

- movie_id references movies.movie_id
- genre_id references genres.genre_id

### Entity Relationship Diagram

![Database Schema](reports/schema.png)

The database structure is defined in:

- sql/schema.sql
- sql/queries.sql

## 10. Exploratory Data Analysis

The exploratory analysis investigates:

- Movie release trends.
- Budget and revenue distributions.
- Rating distributions.
- Genre frequency.
- Financial performance by genre.
- Budget categories.
- Revenue above budget rates.
- Estimated return on investment.
- Pearson and Spearman correlations.
- Relationships between movie characteristics and revenue.

Visualizations are available in reports/figures/.

## 11. Machine Learning

### Mining Task

Supervised learning: Regression.

### Target Variable

Movie revenue in USD.

### Input Features

- Production budget
- Runtime
- Release year
- Release month
- Genre count
- Encoded movie genres

Post-release ratings, popularity and vote counts were
excluded from the predictive features.

Profit and ROI were also excluded because they directly
depend on the target variable.

### Models

1. Dummy Regressor — baseline model.
2. Linear Regression.
3. Random Forest Regressor.
4. Tuned Random Forest Regressor.

### Evaluation Strategy

- Training and testing split: 80/20.
- Random state: 42.
- Cross-validation: 5 folds.
- Hyperparameter tuning: GridSearchCV.
- Model selection based on training cross-validation RMSE.
- Final evaluation using held-out test data.

### Dataset Split

| Category | Records |
|---|---:|
| Total ML records | 3,229 |
| Training records | 2,583 |
| Testing records | 646 |
| Input features | 25 |

### Evaluation Metrics

- MAE: Mean Absolute Error.
- RMSE: Root Mean Squared Error.
- R²: Coefficient of Determination.

### Model Comparison

| Model | MAE (USD) | RMSE (USD) | R² |
|---|---:|---:|---:|
| Dummy Regressor | 124,322,872.46 | 225,340,180.50 | -0.0046 |
| Linear Regression | 82,527,221.56 | 158,777,129.67 | 0.5012 |
| Random Forest | 83,175,272.83 | 155,286,284.47 | 0.5229 |
| Tuned Random Forest | 81,882,028.54 | 154,469,382.43 | 0.5279 |


### Selected Model

**Tuned Random Forest**

| Metric | Result |
|---|---:|
| Test MAE | USD 81,882,028.54 |
| Test RMSE | USD 154,469,382.43 |
| Test R² | 0.5279 |
| RMSE improvement over baseline | 31.45% |

The selected model is saved as models/revenue_model.pkl.

## 12. Interactive Dashboard

The Streamlit application contains six pages.

### Overview

Dataset statistics, movie release trends, genre
distribution and financial performance.

### Movie Explorer

Movie search, filtering, sorting and individual
movie information.

### Genre Analysis

Comparison of genres by revenue, budget, ratings
and estimated ROI.

### Financial Analysis

Budget and revenue relationships, financial categories,
annual trends and correlation analysis.

### Revenue Prediction

Interactive revenue estimation using the selected
machine learning model.

### Model Evaluation

Model comparison, evaluation metrics, cross-validation,
residual analysis and feature importance.

## 13. Installation

Open a terminal in the project directory.

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

## 14. Running the Dashboard

Make sure the DuckDB database and trained model files
are available.

Disconnect DBeaver from the database before launching
the application if a database lock occurs.

Run:

```bash
python -m streamlit run app.py
```

Open the application in a browser:

http://localhost:8501

## 15. Reproducing the Project

Download the original dataset from Kaggle and place
both CSV files in data/raw/.

Open Jupyter Notebook:

```bash
python -m notebook
```

Execute the notebooks in the following order:

1. 01_data_exploration.ipynb
2. 02_data_cleaning.ipynb
3. 03_database_creation.ipynb
4. 04_eda.ipynb
5. 05_machine_learning.ipynb

If necessary, update PROJECT_PATH or DATA_PATH in
the notebooks to match the local project directory.

After running the notebooks, launch app.py using
Streamlit.

## 16. Limitations

- The dataset represents a historical selection of movies
  rather than the entire global movie industry.
- Missing financial records reduce the available training
  dataset and may introduce selection bias.
- Revenue and budget are not adjusted for inflation.
- Marketing and distribution costs are unavailable.
- Revenue minus budget is only a profit proxy.
- Movies can belong to multiple genres.
- Statistical correlation does not establish causation.
- Random train-test splitting does not establish future
  forecasting accuracy.
- Predictions outside the training data range may be
  unreliable.
- Machine learning predictions are estimates rather
  than guaranteed financial outcomes.

## 17. AI Usage

AI tools were used to assist with project planning,
code development, debugging and documentation.

AI-generated suggestions and identified issues are
documented in AI_LOG.md.

## 18. Course Information

Course: Introduction to Data Mining and Storage

Project type: Individual Final Project

Dataset: TMDB 5000 Movie Dataset
