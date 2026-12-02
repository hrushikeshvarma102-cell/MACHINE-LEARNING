# CareerLens — AI-Powered Employee Salary Prediction & Analytics

CareerLens is a salary intelligence and career analytics application that uses an Artificial Neural Network (ANN) to estimate employee salaries based on professional profiles. It combines salary prediction with interactive data visualization to help users explore relationships between experience, job roles, skills and compensation.

> **Demo data notice:** The active prediction model and analytics use synthetic data, not real-world salary observations. Predictions and charts are intended for educational and demonstration purposes, not actual salary benchmarking or employment decisions.

## Project Objectives

- Demonstrate the application of artificial neural networks to salary prediction.
- Estimate annual and monthly salaries from professional profile inputs.
- Explore salary distributions and relationships between career-related variables.
- Present model outputs and data insights through an interactive dashboard.

## Features

| Module | Description |
| --- | --- |
| Salary Prediction | Enter professional profile details to estimate annual and monthly salary. |
| Career Analytics Dashboard | Explore experience versus salary, employment categories, numeric correlations and role comparisons. |
| Dataset Explorer | Dedicated navigation section for exploring the dataset. |
| Model Performance | Dedicated navigation section for model evaluation. |
| Web Scraping | Dedicated navigation section for web scraping. |
| About Project | Project information section. |
| Currency Conversion | Manually adjustable USD-to-INR exchange rate for presenting converted estimates. |

## Application Screenshots

### 1. Salary Prediction Interface

The prediction interface accepts experience, education, job title, location, company size, skills and employment type. The sidebar includes navigation and a manually adjustable currency conversion rate.

![CareerLens salary prediction interface](screenshots/salary-prediction.jpeg)

### 2. Career Analytics — Experience vs. Salary

The interactive scatter plot visualizes annual salary in INR against years of experience, with different colors representing job titles. The dashboard also displays employment-type analytics.

![CareerLens experience versus salary dashboard](screenshots/experience-vs-salary.jpeg)

### 3. Correlation Analysis & Role Comparison

The numeric correlation heatmap shows relationships among experience years, skill count and salary in USD. Users can select multiple job roles for comparison using record counts, median salary and mean salary in INR.

![CareerLens correlation heatmap and role comparison](screenshots/correlation-and-role-comparison.jpeg)

## Technology Stack

| Technology / Concept | Purpose |
| --- | --- |
| Artificial Neural Network (ANN) | Salary prediction using a regression approach. |
| Python / Streamlit | Interactive application interface. |
| Plotly-style interactive charts | Salary and career data visualization. |
| Statistical analysis | Numeric correlations and salary summaries. |

The ANN framework, preprocessing libraries and exact dependency versions should be confirmed from the source code and dependency manifest before reproducing the project.

## Prediction Inputs

| Input | Description |
| --- | --- |
| Experience Years | Number of years of professional experience. |
| Education | Educational qualification. |
| Job Title | Selected professional role. |
| Location | Geographic location of employment. |
| Company Size | Size category of the employer. |
| Skills | Selected professional or technical skills. |
| Employment Type | Full-time, part-time or contract. |

Example roles shown in the dashboard include Data Analyst, Python Developer, BI Analyst, ML Engineer, Data Engineer and Data Scientist.

## Conceptual System Workflow

```mermaid
flowchart TD
    A[Professional profile inputs] --> B[Prepare model inputs]
    B --> C[ANN salary prediction]
    C --> D[Annual salary estimate in USD]
    D --> E[Manual USD to INR conversion]
    E --> F[Annual and monthly estimates in INR]
    G[Synthetic dataset] --> H[Career analytics dashboard]
    H --> I[Salary charts and role comparisons]
```

The diagram represents the application at a conceptual level; exact preprocessing and model implementation are not verified from source code.

### Currency Conversion

The model predicts salaries in USD. The application converts the estimated salary to Indian Rupees using the exchange rate entered by the user.

- **Annual salary (INR)** = Predicted annual salary (USD) × USD-to-INR exchange rate
- **Monthly salary (INR)** = Annual salary (INR) ÷ 12

The screenshots display a manually entered rate of 93 INR per USD. This is a demonstration setting, not a verified live exchange rate. A converted salary for an overseas role is not necessarily representative of Indian-market pay.

## Running Locally

The screenshots show the application running on `http://localhost:8502/`.

To reproduce the application, open the project source folder, create a Python virtual environment, install the project's declared dependencies and launch the Streamlit entry point. For a typical Streamlit project, the following PowerShell commands can be used **if** the source contains `requirements.txt` and `app.py`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py --server.port 8502
```

Replace `app.py` with the actual entry-point filename if it differs. The source files were not supplied with the screenshots, so these commands are an illustrative setup, not a tested installation procedure.

## Model Evaluation

For a salary regression project, useful evaluation metrics include Mean Absolute Error (MAE), Root Mean Squared Error (RMSE) and R². The application includes a Model Performance section, but its actual evaluation results are not shown in the supplied screenshots. No numerical performance claims are made here.

## Limitations

- The active model and analytics use synthetic data rather than verified market observations.
- The exchange rate is manually entered and is not a live market rate.
- Salary predictions are estimates and may not generalize to actual employment markets.
- Correlation does not establish causation.
- Web scraping implementation and model performance have not been verified from source files.

## Future Enhancements

- Train and validate the model using ethically sourced, representative real-world salary data.
- Add automated exchange-rate updates with a timestamp and source.
- Compare the ANN with other regression models using held-out test data.
- Add model explainability and prediction uncertainty estimates.
- Expand job roles, locations and skill coverage.
- Provide exportable salary analytics reports.

---

**CareerLens** | Employee Salary Prediction · Artificial Neural Networks · Career Analytics
