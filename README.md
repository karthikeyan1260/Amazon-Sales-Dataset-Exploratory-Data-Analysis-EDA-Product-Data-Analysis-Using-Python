# 📊 Amazon Product Dataset – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on an Amazon product dataset using Python. It explores product information, identifies data quality issues, analyzes product dimensions, and extracts meaningful insights through statistical analysis and visualization.

## 🎯 Problem Statement

E-commerce datasets contain large volumes of product information, often with missing values, duplicate records, and unstructured descriptions.

The objective is to clean, analyze, and extract meaningful information from raw Amazon product data.

## 🛠️ Technology Stack

- **Programming:** Python
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy
- **Text Processing:** Regular Expressions (RegEx)
- **PDF Generation:** ReportLab, Pillow
- **Environment:** Jupyter Notebook

## ⚙️ Project Workflow

1. **Data Loading:** Import the Amazon dataset using Pandas.
2. **Data Exploration:** Analyze dataset structure, columns, data types, and statistical summaries.
3. **Data Quality Analysis:** Identify missing values, duplicates, and unique product types.
4. **Data Preprocessing:** Clean product titles, bullet points, and descriptions.
5. **Text Processing:** Remove URLs, emails, HTML tags, emojis, and special characters.
6. **Dimension Extraction:** Extract product measurements using Regular Expressions.
7. **Statistical Analysis:** Analyze product length distributions, correlations, and outliers.
8. **Data Visualization:** Generate histograms, box plots, line charts, bar charts, and pie charts.
9. **PDF Report Generation:** Generate an EDA report using a custom Python module.

## 📈 Key Analysis

- Product type distribution.
- Missing and duplicate value analysis.
- Product title and description analysis.
- Product dimension extraction.
- Product length distribution.
- Outlier detection using IQR and percentile methods.
- Correlation and statistical hypothesis testing.
- Product listing comparisons.

## 🌍 Real-World Applications

- E-commerce product catalog management.
- Product information extraction.
- Product data quality improvement.
- Product dimension standardization.
- Product listing analysis.

## 📚 My Learnings

- Practical experience in Exploratory Data Analysis.
- Data cleaning and preprocessing.
- Regular Expressions for text extraction.
- Statistical analysis and outlier detection.
- Data visualization and interpretation.
- Generating PDF reports using Python.

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Add the Dataset

Place `Amazon_Sales.csv` in the project directory.

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Amazon Sales.ipynb` and execute the cells.

### 5. Generate PDF Report

Ensure `notebook_to_eda_pdf.py` is available in the project directory and execute the report-generation cell in the notebook.

## 📁 Project Structure

```text
Amazon-Product-EDA/
│
├── Amazon Sales.ipynb
├── Amazon_Sales.csv
├── notebook_to_eda_pdf.py
├── requirements.txt
├── README.md
│
├── Visualizations/
│
└── EDA Report.pdf
```

## 📦 Requirements

The project dependencies are maintained in `requirements.txt`.

Install all required libraries using:

```bash
pip install -r requirements.txt
```

## 👨‍💻 Author

**Karthikeyan**

Python | Data Analysis | Data Science

---

⭐ If you find this project useful, consider giving the repository a star!

