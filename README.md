# Automated Data Analyser 

### Automated Data Analysis and Report Generation

An interactive Python-based data analysis application that automates data inspection, cleaning, exploratory data analysis (EDA), visualization, and report generation.

The application helps users understand datasets quickly without performing every analysis manually.

---

#### Project Overview

Automated Data Analyser V2 is designed to simplify and automate the data analysis process.

Users can upload CSV or Excel datasets and perform multiple analytical operations through an interactive Streamlit interface.

The application automatically processes datasets, identifies data quality issues, performs analytical operations, generates visualizations, and produces downloadable reports.

---

#### Key Features

- Dataset Upload: Supports CSV and Excel files.
- Data Inspection: Understand dataset structure, columns, and data types.
- Data Cleaning: Handle missing values and duplicate records.
- Exploratory Data Analysis: Analyze numerical and categorical data.
- Data Visualization: Generate interactive and statistical charts.
- Outlier Detection: Identify potential outliers using the IQR method.
- Correlation Analysis: Understand relationships between numerical variables.
- Automated Insights: Generate useful observations from datasets.
- PDF Report Generation: Generate downloadable analytical PDF reports.
- Report Generation: Export analytical results into Excel reports.

---

#### Technologies Used

Technology| Purpose
Python| Programming Language
Pandas| Data Manipulation
NumPy| Numerical Analysis
Matplotlib| Data Visualization
Seaborn| Statistical Visualization
Plotly| Interactive Charts
Streamlit| Web Application
ReportLab| PDF Generation
OpenPyXL| Excel File Handling

---

#### Project Workflow

1. Upload CSV or Excel dataset.
2. Inspect dataset structure.
3. Identify missing values and duplicates.
4. Perform data cleaning.
5. Conduct exploratory data analysis.
6. Analyze numerical and categorical variables.
7. Detect outliers and correlations.
8. Generate interactive visualizations.
9. Identify patterns and automated insights.
10. Generate downloadable PDF and Excel reports.



#### Application Screenshots & Feature Demonstration

The following screenshots demonstrate the application's interface, analytical capabilities, visualizations, and automated reporting features.

1. Main Dashboard

The main dashboard provides an interactive interface for uploading datasets and accessing the application's analytical features.

![Dashboard](screenshots/01_dashboard.png)
.


2. Dataset Overview
   Displays the uploaded dataset's structure, including:

- Total rows and columns.
- Column names.
- Data types.
- Dataset overview.

![Dataset Overview](screenshots/02_dataset_overview.png)

.


3. Data Quality Analysis

Identifies potential data quality issues, including missing values and duplicate records.
![Data Quality](screenshots/03_data_quality.png)
.


4. Categorical Analysis

Analyzes categorical variables to understand unique values, frequency distributions, and category-level patterns.
![Categorical Analysis](screenshots/04_categorical_analysis.png)

.


5. Correlation Analysis

Uses a correlation matrix and heatmap to examine relationships between numerical variables.
![Correlation Analysis](screenshots/05_correlation_analysis.png)

.


6. Interactive Visualizations

Displays interactive charts and graphical representations to make dataset patterns easier to understand.
![Interactive Visualizations](screenshots/06_interactive_visualizations.png)

.


7. Automated Insights

Generates observations from the analyzed dataset to highlight useful patterns and findings.
![Automated Insights](screenshots/07_automated_insights.png)
.


8. Report Download Dashboard

Provides downloadable report options for exporting analytical results.
![Report Download Dashboard](screenshots/08_report_download_dashboard.png)

.


9. Visualization Report

Presents graphical analysis of the dataset through multiple visualizations.
![Visualization Report](screenshots/09_visualization_report.png)

.


10. Categorical Visualization Report

Provides visual analysis of categorical variables and their distributions.
![Categorical Visualization Report](screenshots/10_categorical_visual_report.png)

.


11. Automated PDF Report

Demonstrates the generated PDF report containing structured analytical information and visualizations.
![PDF Report](screenshots/11_pdf_report.png)

.


12. Insights in Generated Report

Displays automatically generated analytical observations within the report.
![Report Insights](screenshots/12_insight_in_report.png)

.


13. Excel Report

Demonstrates the downloadable Excel report containing organized analytical results for further inspection.
![Excel Report](screenshots/13_excel_report.png)


---

#### Installation and Setup

Follow these steps to run the project on your local machine.

Prerequisites

- Python 3.10 or later.
- Git.
- Internet connection for installing dependencies.

1. Clone the Repository

git clone https://github.com/vivekjadhav00/automated-data-analyser-v2.git

2. Navigate to Project Directory

cd automated-data-analyser-v2

3. Install Dependencies

pip install -r requirements.txt

4. Run the Application

streamlit run app.py

5. Access the Application

After executing the command, Streamlit will provide a local URL.

Open that URL in your web browser to access the application.

Upload a CSV or Excel dataset and start automated data analysis.

---

### Developer

Vivek Jadhav

B.Sc. Computer Science | Aspiring Data Analyst

GitHub: "vivekjadhav00" (https://github.com/vivekjadhav00)

---
