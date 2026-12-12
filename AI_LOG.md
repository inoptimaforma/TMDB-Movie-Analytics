# AI Usage Log

## Project Information

**Project:** TMDB Movie Analytics & Revenue Prediction

**Course:** Introduction to Data Mining and Storage

**Project Type:** Individual Final Project

**AI Tool:** OpenAI ChatGPT

## 1. Purpose of AI Usage

AI was used as a supporting tool throughout the project.

Its main purposes included:

- Project planning.
- Dataset exploration.
- Python code development.
- Data cleaning suggestions.
- Database design.
- SQL query development.
- Exploratory data analysis.
- Machine learning implementation.
- Dashboard development.
- Debugging.
- Technical documentation.

AI-generated code was executed locally, and outputs
were inspected during project development.

## 2. AI Interaction Log

The following prompts are summarized rather than
reproduced word for word.

| ID | Tool | Prompt / Task | AI Contribution | Student Action |
|---|---|---|---|---|
| 01 | ChatGPT | Does the TMDB dataset satisfy the project requirements? | Evaluated dataset suitability and proposed a project structure. | Selected the TMDB dataset. |
| 02 | ChatGPT | Help explore the original CSV files. | Generated data inspection and validation code. | Executed the notebook and inspected the outputs. |
| 03 | ChatGPT | Clean and prepare the movie dataset. | Suggested missing-value treatment, JSON parsing and feature engineering. | Executed the cleaning pipeline and generated processed datasets. |
| 04 | ChatGPT | Create a relational DuckDB database. | Proposed three related tables, constraints and SQL queries. | Created the database and inspected it using DBeaver. |
| 05 | ChatGPT | Perform exploratory data analysis. | Generated statistical analysis and visualization code. | Executed the analysis and generated charts. |
| 06 | ChatGPT | Build a revenue prediction model with a baseline. | Suggested regression models, cross-validation and evaluation metrics. | Trained the models and obtained actual evaluation results. |
| 07 | ChatGPT | Create an interactive Streamlit dashboard. | Generated application code with six analytical pages. | Installed dependencies, launched and inspected the application. |
| 08 | ChatGPT | Why does financial performance contain an Unknown category? | Explained missing financial information and suggested a clearer label. | Questioned the interpretation of the dashboard category. |
| 09 | ChatGPT | Why does the number of movies decrease after 2015? | Identified the distinction between dataset coverage and global film production. | Questioned the interpretation of the release-year chart. |
| 10 | ChatGPT | Generate project documentation. | Created a README using saved model evaluation results. | Generated the README and inspected the actual model metrics. |

## 3. Identified AI Errors and Corrections

### Error 1: Missing DuckDB Connection Guidance

**AI suggestion:**

Connect to the DuckDB database from the EDA notebook
using a read-only connection.

**Problem:**

The instructions did not initially account for an
existing DBeaver connection holding a database lock.

The notebook returned an IOException because the
database was occupied by another process.

**Correction:**

DBeaver was disconnected before accessing the
database from Python.

**Lesson learned:**

Database access depends not only on SQL and Python
code but also on connection management and file locks.

---

### Error 2: Incorrect Terminal Command for PowerShell

**AI suggestion:**

Use the following command to enter the project folder:

    cd /d "C:/Users/user/Downloads/TMDB-Movie-Analytics"

**Problem:**

The command is valid in Windows Command Prompt,
but the active terminal was PowerShell.

PowerShell does not support the /d parameter in
this context.

The command produced a ParameterBindingException.

**Correction:**

The PowerShell-compatible command was provided:

    cd "C:/Users/user/Downloads/TMDB-Movie-Analytics"

**Lesson learned:**

Terminal commands must match the active shell
and operating environment.

---

### Error 3: Unverified Streamlit Startup

**AI suggestion:**

Launch Streamlit using subprocess.Popen and
immediately print a success message.

**Problem:**

The code printed "Streamlit started" without
checking whether the server was actually running.

The dashboard could not be reached in the browser.

Creating a subprocess does not guarantee that
the application has started successfully.

**Correction:**

The application was launched directly from
Command Prompt using the Python executable
with Streamlit installed.

The terminal output was used to confirm startup.

**Lesson learned:**

Application startup must be verified using
actual server output or process status.

---

### Error 4: Ambiguous Release-Year Chart Title

**AI suggestion:**

Name the chart "Movie Releases by Year".

**Problem:**

The title could be interpreted as the total number
of movies released worldwide each year.

However, the chart only represents movies
included in the historical TMDB dataset.

The student questioned the sharp decrease in
movie counts after 2015.

**Correction proposed:**

Rename the chart to:

"Number of Movies in the Dataset by Release Year"

Add an explanation of the limited historical
coverage of the dataset.

**Lesson learned:**

Chart titles must accurately describe the
population represented by the underlying data.

## 4. Additional Technical Issues

### Python Environment and Missing Dependencies

The initial Streamlit command returned:

    No module named streamlit

This was an environment and dependency issue,
rather than an error in the machine learning model.

The issue was resolved by installing Streamlit
and launching it through the appropriate Python
executable.

### Notebook File Location

Some notebooks were initially saved outside
the intended project directory.

They also contained duplicate .ipynb extensions.

The files were copied into the project notebooks
directory and renamed appropriately.

## 5. Actual Machine Learning Results

The following results were obtained from local
model execution.

| Model | MAE (USD) | RMSE (USD) | R2 |
|---|---:|---:|---:|
| Dummy Regressor | 124,322,872.46 | 225,340,180.50 | -0.0046 |
| Linear Regression | 82,527,221.56 | 158,777,129.67 | 0.5012 |
| Random Forest | 83,175,272.83 | 155,286,284.47 | 0.5229 |
| Tuned Random Forest | 81,882,028.54 | 154,469,382.43 | 0.5279 |

Selected model: Tuned Random Forest.

These values were obtained from the saved model
evaluation results rather than hypothetical
AI-generated results.

## 6. Responsible AI Usage

AI suggestions were treated as technical assistance
rather than automatically accepted as correct.

The development process included local code execution,
inspection of generated outputs, debugging and
questioning potentially misleading interpretations.

The project has limitations related to missing
financial information, historical dataset coverage,
model prediction errors and generalizability.

The student is responsible for understanding the
implementation and explaining the methodology
and results during the final defence.
