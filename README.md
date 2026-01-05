# 📈 AI-Powered Sales Forecasting Dashboard

## 🔍 Project Overview
This project focuses on building an **AI-powered sales forecasting solution** for a retail business using historical transaction data. The objective is to analyze past sales trends, predict future sales using a time-series forecasting model, and present insights through an interactive **Power BI dashboard** to support data-driven business decisions.

This project was completed as part of **Machine Learning Task 1 by Future Interns**.

---

## 🎯 Business Problem
Retail businesses need accurate sales forecasts to:
- Plan inventory efficiently  
- Optimize staffing and logistics  
- Identify peak and low-demand seasons  
- Improve revenue planning  

This project addresses these needs by forecasting future sales and visualizing insights in a decision-ready dashboard.

---

## 🧠 Solution Approach

### 1️⃣ Data Preparation & Cleaning
- Loaded Superstore retail sales data
- Handled encoding issues
- Converted date columns to proper datetime format
- Aggregated transactional data into **monthly sales**

### 2️⃣ Exploratory Data Analysis (EDA)
- Analyzed historical sales trends
- Identified seasonality and growth patterns
- Visualized monthly sales behavior

### 3️⃣ Time Series Forecasting
- Used **Facebook Prophet** for forecasting
- Modeled yearly seasonality and long-term trends
- Forecasted sales for the next **12 months**
- Generated confidence intervals

### 4️⃣ Business Intelligence Dashboard
- Built an interactive **Power BI dashboard**
- Compared actual vs forecasted sales
- Added KPIs, slicers, and insight cards
- Enabled category, region, and segment-level analysis

---

## 🛠️ Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib
- Facebook Prophet
- Jupyter Notebook (VS Code)
- Power BI Desktop
- GitHub

---

## 📊 Dashboard Features
- 📈 Actual vs Forecasted Sales Line Chart  
- 📅 Monthly & Yearly Sales Trends  
- 🧮 KPI Cards:
  - Total Sales  
  - Average Monthly Sales  
  - Forecasted Next Month Sales  
- 🎛 Interactive Filters:
  - Category  
  - Region  
  - Segment  
- 🧠 Business Insight Text Cards  

---

## 📁 Project Structure
```
AI-Sales-Forecasting/
│
├── sales_forecasting.ipynb
├── Sample - Superstore.csv
├── sales_forecast.csv
├── AI_Sales_Forecasting_Dashboard.pbix
├── README.md
└── Dashboard.pdf (optional)
```

---

## 📌 Key Insights
- Sales exhibit **strong yearly seasonality**, with peaks in later months  
- Forecast indicates **steady growth**, supporting proactive inventory planning  
- Early months show **lower demand**, suggesting promotional opportunities  

---

## 📈 Business Recommendations
- Increase inventory before forecasted peak seasons  
- Optimize promotions during low-demand months  
- Focus marketing on high-performing product categories  
- Use forecasts for staffing and logistics planning  

---

## 🚀 How to Run This Project

### Python (Forecasting)
1. Open `sales_forecasting.ipynb`
2. Install required libraries:
   ```bash
   pip install pandas matplotlib prophet
   ```
3. Run all cells to generate `sales_forecast.csv`

### Power BI (Dashboard)
1. Open `AI_Sales_Forecasting_Dashboard.pbix`
2. Refresh data if required
3. Explore interactive visuals and insights

---

## 📄 Resume-Ready Description
> Developed an AI-powered sales forecasting dashboard using Python and Facebook Prophet to predict retail sales trends. Designed an interactive Power BI dashboard to visualize actual vs forecasted sales and deliver actionable business insights.

---

## 🙌 Acknowledgment
This project was completed as part of **Future Interns – Machine Learning Task 1**.
