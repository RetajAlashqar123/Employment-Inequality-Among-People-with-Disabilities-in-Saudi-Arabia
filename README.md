# Bridging the Employment Gap: People with Disabilities in Saudi Arabia

**Independent Data Science Research | Work in Progress**

*Investigating Employment Inequality, Financial Assistance, and Economic Independence Among People with Disabilities in Saudi Arabia.*

## About the Research

This is an independent research project exploring employment inequalities among people with disabilities in Saudi Arabia.

The goal is to understand how employment patterns differ based on age, gender, and disability type, while also investigating the relationship between financial assistance, employment opportunities, and economic independence.

Through data analysis and interactive visualizations, I aim to identify meaningful patterns and explore how data-driven insights could support more inclusive employment opportunities.

This research is still in progress, with the first stage of data preparation and visualization completed.

## Research Objectives

- Analyze employment patterns among people with disabilities in Saudi Arabia.
- Explore differences in employment statistics across age groups, disability types, and gender.
- Investigate patterns in financial assistance and economic participation.
- Identify potential employment disparities and areas requiring further research.
- Develop evidence-based insights and recommendations to support economic inclusion.

## Research Questions

1. How do employment patterns differ across age groups and disability types?
2. What differences exist between men and women with disabilities in reported employment statistics?
3. Which groups show potential employment disadvantages?
4. How is financial assistance distributed among people with disabilities?
5. What relationship, if any, exists between financial assistance, employment participation, and economic independence?

These questions will be evaluated according to the available data, and not all have been answered at this stage.

## Data Sources

The research uses publicly available Saudi government data and official statistical publications.

### 1. Employment Status of People with Disabilities by Disability Type

**Source:** Saudi Open Data Portal

[Access the Employment Dataset](https://open.data.gov.sa/ar/datasets/view/2e61ac65-0ac1-423b-939e-296eadf7170a)

This is the primary source used for the initial Tableau employment heatmaps.

It includes information on:

- Age groups
- Gender
- Disability types
- Employment status
- Reported employment-count ranges

The data supports comparisons across demographic and disability categories.

**Important:** The values are reported as count bands rather than exact employment totals, and the original reporting year requires verification.

### 2. Disability Statistics Publication 2023

**Source:** General Authority for Statistics (GASTAT)

[View the Official Disability Statistics Publication (PDF)](https://www.stats.gov.sa/documents/20117/2435259/Disability%2BStatistics%2BPublication%2B2023%2BEN.pdf/ac84cc0d-e860-b673-7678-6218f8f50e0a?t=1734056132842)

This publication provides statistical context on disability in Saudi Arabia, including:

- Disability characteristics and demographic distributions
- Disability types and severity
- Occupational status among people with disabilities aged 15 and above

It will support the broader employment analysis and interpretation of findings.

### 3. Financial Assistance for People with Disabilities

**Source:** Ministry of Human Resources and Social Development (HRSD)

[View Official HRSD Service Statistics](https://www.hrsd.gov.sa/ministry/e-participation/feedback/service-statistics)

This official page includes financial-assistance service statistics, including beneficiary counts by gender in its 2022 service-performance table.

These statistics will be examined in the next research phase to provide additional context for financial support.

However, they do not directly link individual financial-assistance recipients to their employment status.

## Data Preparation and Cleaning

Data preparation was performed using **Python and Pandas in Google Colab**.


The datasets were cleaned, transformed, and prepared for Tableau using Python and Pandas in Google Colab.

The notebook documents the data preparation process used in this research.

🔗 **[View the Data Cleaning Notebook on Google Colab](https://colab.research.google.com/drive/1XQxWOBu8J9tyz0NXQuHreGxCTnuRv2Sr?usp=sharing)**


The preparation process includes:

- Inspecting the original datasets and their attributes.
- Identifying missing values and inconsistencies.
- Standardizing relevant categories and field names.
- Transforming data into analysis-ready formats.
- Preserving reported employment-count ranges without replacing them with unsupported exact values.
- Exporting structured datasets for Tableau visualization.

The original Google Colab notebook documents the preparation workflow and will be included in this repository.

## Current Progress: Tableau Visualizations

### Employment Count Bands by Age and Disability Type

The first visualization stage focuses on examining reported employment-count ranges among people with disabilities.

Using Tableau, I developed heatmaps that compare employment-count bands across age groups, disability types, and gender.

The visualizations include both **Arabic and English versions**, allowing the findings to be explored and communicated in both languages.

These heatmaps provide an initial overview of employment-related patterns and help identify groups that may require further investigation.

The charts are descriptive and do not establish employment rates or prove that differences are caused by discrimination.


## Employment Heatmap Visualizations

The following heatmaps explore reported employment-count ranges among people with disabilities in Saudi Arabia, categorized by age group, disability type, and gender.

The visualizations are available in both English and Arabic. Purple represents women, while blue represents men.

### Female Employment Heatmap — English

![Female Employment Heatmap - English](https://github.com/RetajAlashqar123/Employment-Inequality-Among-People-with-Disabilities-in-Saudi-Arabia/blob/main/Employment%20Count%20Bands%20by%20Age%20and%20Disability%20%20Heatmap%20-/Employment%20by%20Age%20and%20Disability%20women%20en.png)

### Male Employment Heatmap — English

![Male Employment Heatmap - English](https://github.com/RetajAlashqar123/Employment-Inequality-Among-People-with-Disabilities-in-Saudi-Arabia/blob/main/Employment%20Count%20Bands%20by%20Age%20and%20Disability%20%20Heatmap%20-/Employment%20by%20Age%20and%20Disability%20men%20en.png)

### خريطة التوظيف الحرارية للنساء — العربية

![Female Employment Heatmap - Arabic](https://github.com/RetajAlashqar123/Employment-Inequality-Among-People-with-Disabilities-in-Saudi-Arabia/blob/main/Employment%20Count%20Bands%20by%20Age%20and%20Disability%20%20Heatmap%20-/Employment%20by%20Age%20and%20Disability%20women%20ar.png)

### خريطة التوظيف الحرارية للرجال — العربية

![Male Employment Heatmap - Arabic](https://github.com/RetajAlashqar123/Employment-Inequality-Among-People-with-Disabilities-in-Saudi-Arabia/blob/main/Employment%20Count%20Bands%20by%20Age%20and%20Disability%20%20Heatmap%20-/Employment%20by%20Age%20and%20Disability%20men%20ar.png)

---

**Note:** These visualizations use reported employment-count bands rather than exact population counts. The charts are descriptive and do not represent employment rates.


## Tools and Technologies

- **Python:** Data processing and preparation
- **Pandas:** Data cleaning and transformation
- **Google Colab:** Data preparation and workflow documentation
- **Tableau:** Data visualization and analytical exploration
- **GitHub:** Research documentation and version control

## Research Progress

- [x] Define the research topic and objectives
- [x] Identify initial Saudi government data sources
- [x] Prepare employment data using Python and Google Colab
- [x] Create employment heatmaps using Tableau
- [x] Develop Arabic and English versions
- [ ] Expand employment inequality analysis
- [ ] Analyze financial-assistance statistics
- [ ] Investigate available indicators of economic independence
- [ ] Develop additional interactive visualizations
- [ ] Build a complete Tableau research dashboard
- [ ] Document findings, recommendations, and limitations
- [ ] Complete the final research report

## Research Limitations

The research currently relies on published, aggregated statistics rather than individual-level employment records.

Some employment values are presented as ranges, while other sources use percentages or beneficiary totals from different reporting periods.

These datasets cannot automatically be combined to determine whether financial assistance influences an individual's employment outcomes.

Therefore, the research will distinguish between descriptive findings, possible associations, and causal relationships.

Any recommendations will be based on the evidence available and will acknowledge limitations in the underlying data.

## Researcher

**Retaj Alashqar**

Data Science Student | Umm Al-Qura University, Saudi Arabia

**Research Type:** Independent Research

**Status:** Ongoing — Started November 2026

This project reflects my interest in using data science to investigate real-world challenges and contribute to a better understanding of employment opportunities and economic inclusion for people with disabilities in Saudi Arabia.

*All original data and statistical publications are credited to their respective government sources.*
