# Online Loan Application Review Analysis & Prediction Dashboard
### Data Analytics | Interactive Dashboard | Time Series Forecasting

## Project Overview

This project focuses on analyzing and forecasting user reviews of online loan applications using data analytics, interactive visualization, and time series forecasting techniques.

The dashboard provides insights into user satisfaction, application ratings, negative review trends, developer response rates, and common complaints across three online lending applications: **Akulaku, Kredivo, and Kredit Pintar**.

By analyzing Google Play Store review data, this project aims to identify patterns in user feedback, compare application performance, and understand recurring issues experienced by users.

The project also incorporates **Prophet forecasting** to predict future review volumes and identify potential trends in user engagement over time.

An interactive dashboard was developed to present analytical results through KPI indicators, comparative visualizations, trend analysis, complaint analysis, and forecasting charts.

## Project Details

| Category | Description |
|----------|-------------|
| **Project Name** | Online Loan Application Review Analysis & Prediction Dashboard |
| **Project Type** | Data Analytics / Dashboard / Forecasting |
| **Dataset** | Google Play Store reviews of Akulaku, Kredivo, and Kredit Pintar |
| **Data Period** | April – November 2026 |
| **Background** | Online lending applications receive user feedback through Google Play Store reviews. These reviews provide valuable information about user satisfaction, application performance, service quality, and recurring complaints. This project was developed to analyze review patterns, compare application performance, and forecast future review trends. |
| **Objectives** | Analyze user reviews, compare application performance, identify negative review patterns, explore recurring complaints, and forecast future review volumes. |
| **Applications Analyzed** | Akulaku, Kredivo, Kredit Pintar |
| **Forecasting Method** | Prophet |
| **Dashboard** | Interactive analytical dashboard |

---

## Business Objectives

The main objectives of this project are:

1. Analyze Google Play Store reviews of online loan applications.
2. Compare user ratings and review volumes across Akulaku, Kredivo, and Kredit Pintar.
3. Identify negative review percentages and monitor user satisfaction trends.
4. Analyze developer response rates to evaluate responsiveness to user feedback.
5. Identify common complaints and recurring issues reported by users.
6. Analyze monthly review trends and changes in user feedback.
7. Apply Prophet forecasting to predict future review volumes.
8. Evaluate forecasting performance using Mean Absolute Percentage Error (MAPE).
9. Develop an interactive dashboard to communicate analytical insights and support data-driven evaluation.

---

## Dataset Description

The dataset consists of Google Play Store reviews collected for three online lending applications:

- Akulaku
- Kredivo
- Kredit Pintar

The data is used to analyze user ratings, review volumes, negative feedback, developer responses, and complaint categories.

### Dataset Information

| Category | Description |
|----------|-------------|
| Data Source | Google Play Store reviews |
| Applications | Akulaku, Kredivo, Kredit Pintar |
| Analysis Period | April – November 2026 |
| Data Type | User reviews and application performance indicators |
| Main Analysis | Ratings, review volume, negative reviews, response rates, and complaint categories |
| Forecasting | Monthly review volume prediction |
| Forecasting Model | Prophet |

### Dataset Variables & Analytical Indicators

| Variable | Description |
|----------|-------------|
| Application Name | Name of the online lending application |
| Review Date | Date or period when the review was submitted |
| Rating | User rating given to the application |
| Review Volume | Total number of reviews |
| Negative Review Percentage | Percentage of negative reviews |
| Developer Response Rate | Percentage of reviews receiving developer responses |
| Complaint Category | Classification of recurring user complaints |
| Monthly Review Volume | Number of reviews recorded each month |
| Forecasted Review Volume | Predicted number of reviews for future periods |

*The variables above describe the dashboard's analytical indicators and should not be interpreted as a complete list of original raw dataset columns.*

### Dataset Overview

The dashboard analyzes a total of **88,657 reviews** across the three applications during the comparison period.

| Application | Total Reviews | Average Rating | Negative Reviews |
|-------------|--------------:|---------------:|-----------------:|
| Akulaku | 33,454 | 4.05 | 22.57% |
| Kredivo | 44,860 | 4.47 | 11.69% |
| Kredit Pintar | 10,343 | 3.71 | 30.61% |
| **Overall** | **88,657** | **4.22** | **18.00%** |

---

## Review Analysis

The dashboard evaluates user feedback through several analytical indicators.

### 1. Application Rating Analysis

Analyzes average user ratings to understand how users evaluate each application.

| Application | Average Rating |
|-------------|---------------:|
| Akulaku | 4.05 |
| Kredivo | 4.47 |
| Kredit Pintar | 3.71 |

### 2. Review Volume Analysis

Compares the number of reviews received by each application to identify differences in user feedback volume.

- Akulaku: 33,454 reviews
- Kredivo: 44,860 reviews
- Kredit Pintar: 10,343 reviews

### 3. Negative Review Analysis

Examines the percentage of negative reviews to identify applications with higher levels of user dissatisfaction.

- Akulaku: 22.57%
- Kredivo: 11.69%
- Kredit Pintar: 30.61%

### 4. Developer Response Analysis

Evaluates the developer response rate as an indicator of responsiveness to user feedback.

- Akulaku: 29.77%
- Kredivo: 99.91%
- Kredit Pintar: 99.72%

### 5. Complaint Analysis

Identifies recurring issues and complaint categories based on user reviews.

The dashboard examines several complaint categories:

- Application rejection or submission failure
- Credit limit issues
- Bills, overdue payments, and penalties
- Interest rates and additional fees
- Collection practices and personal data concerns
- OTP and login problems
- Facial verification issues

---

## Dashboard Features

The dashboard consists of several main analytical components.

### 1. Executive Summary

Provides an overview of overall application performance through key performance indicators (KPIs).

- Total number of reviews
- Overall average rating
- Negative review percentage
- Developer response rate
- Comparative application performance

### 2. Application Performance Comparison

Allows users to compare the performance of Akulaku, Kredivo, and Kredit Pintar.

- Total review comparison
- Average rating comparison
- Negative review percentage
- Developer response rate
- Application-level performance indicators

### 3. Review Trend Analysis

Visualizes monthly review patterns to identify changes in user feedback over time.

- Monthly review volume
- Review trend comparison
- Negative review percentage trends
- Application-level monthly performance

### 4. Rating Distribution Analysis

Displays the distribution of user ratings to understand how users evaluate each application.

- One-star to five-star rating distribution
- Rating percentage comparison
- Application-level rating distribution

### 5. Complaint Analysis

Highlights recurring complaints and potential service issues.

- Complaint category comparison
- Application-level complaint distribution
- Collection and personal data concerns
- Credit limit and billing issues
- Application submission and verification problems

### 6. Forecasting Analysis

Uses Prophet to estimate future review volumes based on historical monthly review data.

- Monthly review forecasting
- Historical and predicted trend visualization
- Application-level forecasting
- Forecasting performance evaluation
- MAPE comparison

### Interactive Dashboard Features

- KPI monitoring
- Application comparison
- Monthly trend visualization
- Rating distribution charts
- Complaint analysis
- Forecast visualization
- Application-level analytical comparison

---

## Forecasting Methodology

The project incorporates **Prophet**, a time series forecasting method, to predict future review volumes based on historical monthly review data.

The forecasting process is designed to identify potential changes in review activity for each application.

### Forecasting Workflow

```text
Historical Google Play Reviews
          |
          ▼
[1] Data Preparation
    Organize review data by month
          |
          ▼
[2] Time Series Aggregation
    Calculate monthly review volumes
          |
          ▼
[3] Forecasting Model
    Apply Prophet
          |
          ▼
[4] Model Prediction
    Generate future review volume estimates
          |
          ▼
[5] Model Evaluation
    Calculate MAPE
          |
          ▼
[6] Visualization
    Display historical and forecast trends
          |
          ▼
[7] Analytical Insights
    Interpret predicted review patterns
```

### Prophet Forecasting

Prophet is used to model historical time series patterns and generate future review volume predictions.

The forecasting analysis is performed separately for:

1. Akulaku
2. Kredivo
3. Kredit Pintar

The results are presented through forecasting visualizations to compare historical review activity with predicted future trends.

### Forecasting Evaluation

Forecasting performance is evaluated using Mean Absolute Percentage Error (MAPE).

The MAPE results are:

| Application | Prophet MAPE | Naive MAPE |
|-------------|-------------:|-----------:|
| Akulaku | 13.2% | 18.5% |
| Kredivo | 6.1% | 9.2% |
| Kredit Pintar | 11.0% | 38.3% |

Based on these results, Prophet achieves lower MAPE values than the Naive baseline for all three applications in the reported evaluation.

*Lower MAPE values indicate smaller percentage forecasting errors within the evaluated data.*

---

## Key Findings & Analytical Insights

The analysis provides several insights into the performance of the three online lending applications.

### 1. Overall User Satisfaction

The three applications achieve a combined average rating of **4.22**, with approximately **18% negative reviews**.

Although the overall rating is relatively high, negative feedback remains an important indicator for evaluating service quality.

### 2. Application Performance Comparison

Kredivo records the highest average rating at **4.47**, followed by Akulaku at **4.05** and Kredit Pintar at **3.71**.

Kredivo also has the largest review volume, with 44,860 reviews.

### 3. Negative Review Analysis

Kredit Pintar records the highest negative review percentage at **30.61%**.

This indicates a greater proportion of negative feedback compared with Akulaku and Kredivo during the analyzed period.

### 4. Developer Response Rate

Kredivo has the highest developer response rate at **99.91%**, while Akulaku records the lowest rate at **29.77%**.

This comparison provides insight into differences in developer responsiveness to user feedback.

### 5. Complaint Analysis

The dashboard identifies several recurring complaint categories.

Some notable findings include:

- Credit limit complaints are relatively prominent in Akulaku.
- Billing, overdue payment, and penalty complaints are relatively prominent in Kredivo.
- Collection and personal data concerns have the highest proportion in Kredit Pintar among the three applications.

### 6. Review Trend Analysis

The monthly review volume shows a decline from October to November 2026 across all three applications.

- Akulaku: approximately 30% decline.
- Kredivo: approximately 18% decline.
- Kredit Pintar: approximately 13% decline.

This pattern indicates a reduction in review activity during the final analyzed month. The dashboard does not establish the underlying cause of this decline.

### 7. Forecasting Performance

Prophet achieves the following MAPE results:

- Akulaku: 13.2%
- Kredivo: 6.1%
- Kredit Pintar: 11.0%

Kredivo records the lowest MAPE among the three applications, indicating the smallest percentage forecasting error in the reported evaluation.

---

## Methodology

The project follows a structured analytical workflow.

1. **Data Understanding** – Understanding Google Play Store review data and the analytical requirements.
2. **Data Preparation** – Preparing review data for analysis and comparison.
3. **Data Aggregation** – Organizing review records into monthly summaries.
4. **Exploratory Data Analysis** – Examining review volume, ratings, negative feedback, and developer response rates.
5. **Comparative Analysis** – Comparing application performance across the three online lending platforms.
6. **Complaint Analysis** – Examining recurring complaint categories and their distribution.
7. **Time Series Forecasting** – Applying Prophet to predict future monthly review volumes.
8. **Model Evaluation** – Evaluating forecasting performance using MAPE and comparing it with a Naive baseline.
9. **Data Visualization** – Presenting analytical findings through interactive charts and dashboard components.
10. **Dashboard Development** – Developing an interactive dashboard to communicate insights and forecasting results.

---

## Tools & Technical Skills

### Tools & Technologies

| Tool / Technology | Application |
|-------------------|-------------|
| Flutter | Dashboard application development |
| Dart | Dashboard programming language |
| fl_chart | Data visualization and chart development |
| Prophet | Time series forecasting |
| Google Play Store Reviews | Review data source |
| VS Code | Development environment |

*The table lists the technologies associated with the dashboard implementation and analysis. Additional data preparation tools can be included if they were used in the actual workflow.*

### Technical Skills Demonstrated

- Data Analytics
- Exploratory Data Analysis (EDA)
- Data Cleaning and Preparation
- Data Aggregation
- Data Visualization
- Dashboard Development
- KPI Monitoring
- Comparative Analysis
- Review Trend Analysis
- Complaint Analysis
- Time Series Analysis
- Time Series Forecasting
- Prophet Forecasting
- Forecast Evaluation
- Mean Absolute Percentage Error (MAPE)
- Flutter Development
- Dart Programming

---

## Data Quality & Limitations

- The analysis depends on the quality and representativeness of the available Google Play Store review data.
- User ratings do not always fully represent the actual experience expressed in written reviews.
- Negative review percentages should be interpreted according to the classification or calculation rules used in the dataset.
- Complaint categories depend on the consistency and accuracy of the underlying categorization process.
- Historical review patterns do not guarantee future review activity.
- Prophet forecasting performance depends on the available historical data and time series patterns.
- Forecasting results should be interpreted as estimates rather than guaranteed future outcomes.
- A decline in review volume does not necessarily indicate an improvement or deterioration in application quality.

---

## Project Deliverable

The main deliverable of this project is an interactive **Online Loan Application Review Analysis & Prediction Dashboard**.

The dashboard provides a consolidated view of user feedback across Akulaku, Kredivo, and Kredit Pintar.

It allows users to:

- Monitor application performance through KPI indicators.
- Compare ratings and review volumes.
- Analyze negative review trends.
- Evaluate developer response rates.
- Identify recurring user complaints.
- Explore historical review patterns.
- View future review volume predictions using Prophet.
- Compare forecasting performance using MAPE.

### Dashboard Access

📥 **[Download Dashboard_Pinjol_Hitam_Merah.xlsx](https://github.com/diyassetiyoadii/Online-Loan-Application-Review-Analysis-Prediction-Dashboard/raw/refs/heads/main/Dashboard_Pinjol_Hitam_Merah.xlsx)**

*Click the link above to download the Excel dashboard.*

---

## Author

**Amanda Diyas Setiyoadi**


Interested in Data Analytics, Data Visualization, Predictive Analytics, and Dashboard Development.

---

*Developed as a Data Analytics & Forecasting Portfolio Project.*
