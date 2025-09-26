# Loan Default & Overview Dashboard

### Dashboard Link : [View Dashboard](https://app.powerbi.com/links/rwluFABUYj?ctid=f5410ffc-6e44-4b90-ae76-efeeaafbdf4f&pbi_source=linkShare&bookmarkGuid=83957c33-5385-47a2-9c74-b4dc88336d0b)

## Problem Statement

This dashboard helps financial institutions understand loan default patterns and risk assessment metrics. It enables banks and lending organizations to analyze customer profiles, identify high-risk segments, and make data-driven decisions to minimize loan defaults. Through comprehensive analysis of demographics, employment types, credit scores, and loan purposes, institutions can optimize their lending strategies and improve risk management processes.

The dashboard reveals that unemployment (29.17%) and part-time employment (25.89%) show the highest default rates, indicating these segments require enhanced risk assessment. With default rates fluctuating between 11.50% to 11.75% over the analyzed period, there's clear need for improved risk prediction models.

### Dashboard Structure

The dashboard consists of 3 main pages:
1. **Loan Default & Overview** - High-level KPIs and default analysis
2. **Applicant Demographics & Financial Profile** - Customer segmentation and loan distribution
3. **Financial Risk Metrics** - Year-over-year trends and risk assessment

## Data Source

- **Primary Source**: SQL Database
- **Data Integration**: Data uploaded to SQL database, then connected to Power BI using SQL queries
- **Key Tables**: Loan_default (main fact table)

## Steps Followed

### Step 1: Data Connection & Preparation
- Connected Power BI to SQL database containing loan default data
- Imported data using custom SQL queries for optimized performance
- Verified data quality and handled missing values

### Step 2: Data Modeling & Calculated Columns
Created essential calculated columns for analysis:

**Age Group Classification:**
```dax
Age Group = 
IF('Loan_default'[Age] <= 19,"Teen",
    IF('Loan_default'[Age]<=39, "Adults",
        IF('Loan_default'[Age]<=59, "Middle Age Adults",
        "Senior Citizens")))
```

**Credit Score Segmentation:**
```dax
Credit Score bins = 
if(Loan_default[CreditScore]<400,"Very Low",
    IF(Loan_default[CreditScore]<=450, "Low",
        IF('Loan_default'[CreditScore]<= 650, "Medium",
        "High")))
```

**Income Bracket Classification:**
```dax
Income Bracket = 
SWITCH(
    TRUE(),
    Loan_default[Income] <30000, "Low Income",
    'Loan_default'[Income] >= 30000 && 'Loan_default'[Income] < 60000, 
    "Medium Income",
    'Loan_default'[Income]>= 60000, 
    "High Income"
)
```

**Year Extraction:**
```dax
Year = YEAR('Loan_default'[Loan_Date_DD_MM_YYYY].[Date])
```

### Step 3: Initial Data Analysis & Visualization Design
- Applied consistent color scheme with burgundy header theme
- Created basic visualizations to understand data patterns
- Identified key metrics needed for loan default analysis

### Step 4: Page 1 - Loan Default & Overview
Built the main overview page with essential KPIs and created measures as needed:

Loan Amount by Purpose (for loan distribution analysis):
```dax
Loan Amount by Purpose = 
SUMX(FILTER('Loan_default',NOT(ISBLANK('Loan_default'[LoanAmount]))),'Loan_default'[LoanAmount])
```

Average Income by Employment Type (to analyze income patterns):
```dax
Average Income by Employment Type = 
CALCULATE(AVERAGE('Loan_default'[Income]),ALLEXCEPT('Loan_default','Loan_default'[EmploymentType]))
```

Default Rate by Employment Type (for risk assessment):
```dax
Default Rate by Employment Type = 
VAR TotalRecords = COUNTROWS(ALL('Loan_default'))
VAR DefaultCases = COUNTROWS(FILTER('Loan_default','Loan_default'[Default] = TRUE()))
RETURN
CALCULATE(DIVIDE(DefaultCases,TotalRecords))*100
```

Average Loan by Age Group (for demographic analysis):
```dax
Average Loan by Age Group = 
AVERAGEX(VALUES('Loan_default'[Age Group]),AVERAGE('Loan_default'[LoanAmount]))
```

Default Rate by Year (for temporal trend analysis):
```dax
Default Rate by Year = 
var totalloans = CALCULATE(COUNTROWS('Loan_default'),ALLEXCEPT('Loan_default','Loan_default'[Year]))
var defaultloans = CALCULATE(COUNTROWS(FILTER('Loan_default','Loan_default'[Default]= TRUE())), ALLEXCEPT('Loan_default','Loan_default'[Year]))
RETURN
DIVIDE(defaultloans,totalloans)*100
```

### Step 5: Page 2 - Applicant Demographics & Financial Profile
Developed detailed customer segmentation analysis and created specific measures:

Median by Credit score bins (for credit score impact analysis):
```dax
Median by Credit score bins = 
MEDIANX('Loan_default','Loan_default'[LoanAmount])
```

Average loan Amount (High Credit) (for high-credit customer analysis):
```dax
Average loan Amount (High Credit) = 
AVERAGEX(FILTER('Loan_default','Loan_default'[Credit Score bins] = "High"),'Loan_default'[LoanAmount])
```

Total Loan (Credit Bins) (for adults credit analysis):
```dax
Total Loan (Credit Bins) = 
CALCULATE(SUM('Loan_default'[LoanAmount]),Loan_default[Age Group] = "Adults", ALLEXCEPT('Loan_default',Loan_default[Age],Loan_default[Age Group],'Loan_default'[Credit Score bins],Loan_default[CreditScore]))
```

Total Loan ("Middle Age Adults") (for middle-age segment analysis):
```dax
Total Loan ("Middle Age Adults") = 
SUMX(FILTER('Loan_default',Loan_default[Age Group] = "Middle Age Adults"), 'Loan_default'[LoanAmount])
```

Loans by Education Type (for education-based distribution):
```dax
Loans by Education Type = 
COUNTROWS(FILTER('Loan_default',NOT(ISBLANK('Loan_default'[LoanID]))))
```

### Step 6: Page 3 - Financial Risk Metrics
Created advanced risk metrics for year-over-year analysis:

YoY Loan Amount Change (for loan volume trend analysis):
```dax
YoY Loan Amount Change = 
DIVIDE(
    CALCULATE(SUM('Loan_default'[LoanAmount]), 'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY]))) -
    CALCULATE(SUM('Loan_default'[LoanAmount]), 'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY])) - 1)
    , CALCULATE(SUM('Loan_default'[LoanAmount]), 'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY])) - 1),0)*100
```

YOY Default Loan Change (for default trend analysis):
```dax
YOY Default Loan Change = 
DIVIDE(
    CALCULATE(COUNTROWS(FILTER('Loan_default','Loan_default'[Default] = TRUE())),'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY]))) -
    CALCULATE(COUNTROWS(FILTER('Loan_default','Loan_default'[Default] =TRUE())),'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY])) -1 )
    ,CALCULATE(COUNTROWS(FILTER('Loan_default','Loan_default'[Default] =TRUE())),'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY])) -1 ),0)*100
```

YTD Loan Amount (for year-to-date analysis with filtering):
```dax
YTD Loan Amount = 
CALCULATE(SUM('Loan_default'[LoanAmount]),DATESYTD('Loan_default'[Loan_Date_DD_MM_YYYY]),ALLEXCEPT('Loan_default',Loan_default[Credit Score bins],Loan_default[MaritalStatus]))
```

### Step 7: Interactive Elements & Filters
- Added Decomposition tree for Income Bracket and Employment Type filtering
- Implemented cross-page navigation with consistent user experience  
- Created drill-down capabilities from summary to detailed views

### Step 8: Dashboard Publishing
- Published to Power BI Service with appropriate permissions
- Configured automatic data refresh from SQL source
- Set up bookmark navigation between dashboard pages

# Dashboard Snapshots

## Page 1: Loan Default & Overview
![Loan Default Overview](https://github.com/user-attachments/assets/da9cdc80-9130-444e-a15a-98fb46fc59ab)


## Page 2: Applicant Demographics & Financial Profile  
![Demographics Profile](https://github.com/user-attachments/assets/9f35776f-64c0-42e9-86e6-7a6505d32cf5)



## Page 3: Financial Risk Metrics
![Risk Metrics](https://github.com/user-attachments/assets/1b8cf440-eb21-42c5-a248-e5d9c8186236)


# Key Insights

## [1] Overall Default Analysis

**Total Loan Portfolio Analysis:**
- Home loans represent the highest loan amounts (₹6545M)
- Business loans follow with ₹6522M  
- Education loans account for ₹6511M
- Auto loans: ₹6501M
- Other purposes: ₹6498M

![Total Loan Portfolio Analysis](https://github.com/user-attachments/assets/fbfb3a8d-930e-4bad-998e-66fc5cc86185)

**Default Rate by Employment Type:**
- Unemployed: 29.17% (highest risk segment)
- Part-time: 25.89%
- Self-employed: 24.62%  
- Full-time: 20.31% (lowest default rate)

![Default Rate by Employment Type](https://github.com/user-attachments/assets/aa63f794-55d5-43a2-880b-f776c9cdf6ff)



## [2] Demographic Insights

**Age Group Analysis:**
- Adults (20-39): Highest average loan amount ₹127,901
- Middle Age Adults (40-59): ₹127,459
- Senior Citizens (60+): ₹127,355
- Teens (≤19): Lowest at ₹126,674

![ Demographic Insights](https://github.com/user-attachments/assets/ea661800-e68e-42d0-b9d4-a7f7128f7723)


**Credit Score Impact:**
- Low credit scores receive highest median loan amounts (₹128,565)
- High credit scores: ₹127,149 median loan amount
- Inverse relationship between credit score and loan amount suggests risk-based pricing

![Credit Score Impact](https://github.com/user-attachments/assets/699de483-e978-4204-8ddb-9bcac0957624)


**Education Level Distribution:**
- Bachelor's degree holders: 64,360 loans (highest volume)
- High School: 63,903 loans
- Master's degree: 63,541 loans
- PhD: 63,537 loans

![Credit Score Impact](https://github.com/user-attachments/assets/0a252c58-9fab-47f1-9c2a-f8bc0034becc)


## [3] Financial Risk Trends

**Year-over-Year Performance:**
- Default rates fluctuated between 11.50% (2014, 2017) and 11.75% (2016)
- Peak default rate of 11.70% in 2015
- Loan amount growth showed significant volatility with peaks in 2015 (+1.73%) and 2018 (+1.72%)

![Financial Risk Trends](https://github.com/user-attachments/assets/d44e2cce-0542-47ce-b63d-9220fdeb4015)



**Credit Score & Marital Status Analysis:**
- YTD loan distribution varies significantly across credit score segments
- Married individuals across all credit categories show consistent lending patterns
- Single and divorced applicants show different risk profiles

![Credit Score & Marital Status Analysis](https://github.com/user-attachments/assets/23076074-c4de-40f2-a835-4aa6e9efa653)



## [4] Risk Management Recommendations

### High-Risk Segments:
1. **Unemployed applicants** (29.17% default rate) - Require enhanced screening
2. **Part-time workers** (25.89% default rate) - Consider income stability metrics  
3. **Low credit score applicants** - Despite higher loan amounts, need monitoring

### Optimization Opportunities:
1. **Full-time employees** show lowest default rates - potential for portfolio growth
2. **Adults age group** represents stable lending segment
3. **Education loan segment** shows consistent performance

### Portfolio Diversification:
- Home loans dominate portfolio - consider balanced approach
- Geographic and industry diversification recommended
- Seasonal trend analysis needed for better risk prediction

## [5] Technical Implementation

**Dashboard Features:**
- Interactive filtering by Income Bracket and Employment Type
- Cross-page navigation with consistent user experience  
- Real-time calculations using DAX measures
- Drill-down capabilities from summary to detailed views
- Year-over-year trend analysis with variance calculations

**Performance Optimizations:**
- SQL-based data source for improved query performance
- Calculated columns created at data model level
- Measure tables organized by dashboard page for maintenance

This comprehensive analysis enables data-driven lending decisions and proactive risk management strategies for financial institutions.
