# Telco Customer Churn Analysis

## Data Analysis Capstone Project - Novexa Technologies

---

## Project Title
**Telco Customer Churn Analysis: Identifying Key Drivers and Developing Retention Strategies**

---

## Business Problem
Customer churn is a critical challenge for telecommunications companies. Losing customers to competitors results in significant revenue loss and increased acquisition costs. Understanding why customers leave and identifying at-risk customers is essential for developing effective retention strategies.

The company has a **26.5% churn rate**, meaning approximately 1 in 4 customers leave. This analysis aims to identify the key factors driving churn and provide actionable recommendations to reduce customer attrition.

---

## Dataset Source/Link
- **Dataset:** Telco Customer Churn
- **Provider:** IBM (Sample Dataset)
- **Repository:** [IBM Telco Customer Churn on GitHub](https://github.com/IBM/telco-customer-churn-on-icp4d)
- **Size:** 7,043 customers × 21 features
- **License:** Open Data

---

## Project Objectives
1. Identify key factors that influence customer churn
2. Analyze customer demographics and service usage patterns
3. Determine which services are most associated with retention
4. Provide actionable recommendations to reduce churn
5. Create a profile of customers most likely to churn

---

## Tools and Technologies
- **Programming Language:** Python 3.12
- **Libraries:**
  - pandas - Data manipulation and analysis
  - numpy - Numerical computing
  - matplotlib - Data visualization
  - seaborn - Statistical data visualization
  - jupyter - Interactive notebook environment
  - reportlab - PDF generation
- **Environment:** Jupyter Notebook

---

## Project Structure
```
Novexa-Task-15-Data-Analysis-Capstone/
│
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
│
├── dataset/
│   └── dataset.csv                    # Telco Customer Churn dataset
│
├── analysis/
│   └── data_analysis_capstone.ipynb   # Complete analysis notebook
│
├── report/
│   └── Data_Analysis_Report.pdf       # Professional PDF report
│
└── presentation/
    └── Data_Analysis_Presentation.pdf # Presentation slides
```

---

## How to Run the Notebook

### Prerequisites
1. Python 3.8 or higher installed
2. pip package manager

### Installation
1. Clone or download the project
2. Navigate to the project directory
3. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Analysis
1. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
2. Navigate to `analysis/data_analysis_capstone.ipynb`
3. Run all cells (Cell → Run All)

### Expected Output
- Complete exploratory data analysis
- 15+ visualizations
- Key business findings and recommendations
- Statistical insights from the data

---

## Key Findings

### 1. Overall Churn Rate
- **26.5%** of customers churn (1,869 out of 7,043)
- **73.5%** of customers are retained (5,174 out of 7,043)

### 2. Contract Type Impact
| Contract Type | Churn Rate |
|---------------|------------|
| Month-to-month | 42.7% |
| One year | 11.3% |
| Two year | 2.8% |

### 3. Internet Service Impact
| Internet Service | Churn Rate |
|------------------|------------|
| Fiber optic | 41.9% |
| DSL | 19.0% |
| No internet | 7.4% |

### 4. Payment Method Impact
| Payment Method | Churn Rate |
|----------------|------------|
| Electronic check | 45.3% |
| Mailed check | 19.1% |
| Bank transfer | 16.7% |
| Credit card | 15.2% |

### 5. Tenure Impact
- Average tenure of churned customers: **17.9 months**
- Average tenure of retained customers: **37.6 months**

### 6. Monthly Charges Impact
- Average monthly charges (churned): **$74.44**
- Average monthly charges (retained): **$61.27**

### 7. Senior Citizen Impact
- Senior citizens: **41.7%** churn rate
- Non-senior citizens: **23.6%** churn rate

---

## Business Recommendations

### 1. Promote Long-Term Contracts
- Offer incentives for customers to switch from month-to-month to annual/biennial contracts
- Provide discounts or additional services for long-term commitments
- Expected impact: Reduce churn by up to 40% for converted customers

### 2. Address Fiber Optic Service Issues
- Investigate service quality concerns among fiber optic customers
- Consider price adjustments or service improvements
- Implement targeted retention offers for fiber optic customers

### 3. Enhance New Customer Experience
- Implement a comprehensive onboarding program
- Provide dedicated support during the first 12 months
- Assign customer success managers to new accounts

### 4. Promote Value-Added Services
- Bundle TechSupport and OnlineSecurity with basic plans
- Offer free trials for security and support services
- Educate customers on the benefits of these services

### 5. Encourage Automatic Payments
- Provide discounts or incentives for auto-pay enrollment
- Simplify the payment process for electronic check users
- Target electronic check users for payment method migration

### 6. Senior Citizen Retention Program
- Develop targeted retention offers for senior citizens
- Provide specialized customer service for seniors
- Create senior-friendly service packages

### 7. Pricing Strategy Review
- Review pricing competitiveness across all segments
- Consider loyalty discounts for long-term customers
- Implement tiered pricing based on service usage

---

## Expected Business Impact
By implementing these recommendations, the company can potentially:
- Reduce overall churn rate by **30-40%**
- Increase customer lifetime value
- Improve customer satisfaction and loyalty
- Generate significant revenue retention

---

## Author/Project Information
- **Organization:** Novexa Technologies
- **Project:** Task 15 - Data Analysis Capstone Project
- **Date:** August 2026
- **Dataset Source:** IBM Telco Customer Churn Dataset

---

## License
This project uses the IBM Telco Customer Churn Dataset which is available as open data for educational and research purposes.
