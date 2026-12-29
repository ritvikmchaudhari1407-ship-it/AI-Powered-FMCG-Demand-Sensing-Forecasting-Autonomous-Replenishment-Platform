# AI-Powered FMCG Demand Sensing, Forecasting & Autonomous Replenishment Platform

### Turning FMCG sales data into intelligent demand forecasts and smarter inventory decisions.

**What if an FMCG business could predict what customers will buy, identify potential stockouts before they happen, and automatically recommend when and how much inventory to replenish?**

This project aims to build an AI-powered supply chain intelligence platform that transforms historical sales, inventory, pricing, and promotional data into predictive insights and actionable replenishment recommendations. By integrating time-series forecasting, machine learning, SQL-based data engineering, and inventory optimisation, the platform addresses critical challenges in FMCG demand planning and distribution.

---

## 1. Project Overview

Fast-Moving Consumer Goods (FMCG) businesses operate in a dynamic environment characterised by changing consumer preferences, seasonal demand, promotional campaigns, fluctuating sales, and complex distribution networks.

Traditional inventory planning methods often struggle to respond quickly to these changes, resulting in:
- Stockouts and lost sales opportunities.
- Excess inventory and increased holding costs.
- Inaccurate demand forecasts.
- Inefficient replenishment planning.
- Poor visibility into product-level and regional demand.

This project proposes an integrated decision-support platform that combines predictive analytics and inventory optimisation to make supply chain planning more accurate, responsive, and efficient.

The ultimate objective is to move from **reactive inventory management to predictive and data-driven replenishment planning.**

## 2. Key Objectives

- Forecast future product demand using historical sales patterns and external demand signals.
- Identify seasonal trends, promotional impacts, and regional variations.
- Optimise inventory levels using safety stock and reorder point calculations.
- Identify products at risk of stockouts or overstocking.
- Generate intelligent replenishment recommendations.
- Evaluate forecasting accuracy and inventory performance through interactive dashboards.

## 3. Core Modules

### Module 1: Data Engineering & Demand Intelligence

Build a structured data pipeline to collect, clean, transform, and analyse FMCG sales and inventory data.

Key activities:
- Sales transaction processing.
- Product, category, and regional segmentation.
- Missing value and outlier treatment.
- Daily, weekly, and monthly demand aggregation.
- Identification of seasonal and promotional patterns.
- SQL-based analytical queries using PostgreSQL.

### Module 2: AI-Powered Demand Forecasting

Develop forecasting models to predict future demand at product, category, and regional levels.

**Forecasting techniques:**
- Moving Average – baseline demand estimation.
- Exponential Smoothing – trend and seasonality modelling.
- ARIMA – time-series forecasting.
- SARIMA – seasonal demand forecasting.
- XGBoost – machine learning-based demand prediction.

**Potential demand-related features:**
- Historical sales.
- Day, week, and month.
- Seasonality and holidays.
- Product category.
- Selling price.
- Promotional activity.
- Regional demand patterns.
- Previous-period sales and lag features.

The models will be compared against baseline forecasts to identify the most suitable approach for different demand patterns.

### Module 3: Inventory & Supply Chain Optimisation

Convert predicted demand into practical inventory decisions.

Key techniques:

**Safety Stock**

Determines additional inventory required to protect against demand and lead-time uncertainty.

**Reorder Point (ROP)**

Identifies the inventory level at which a replenishment order should be triggered.

**ABC Analysis**

Classifies products according to their contribution to inventory value.

**XYZ Analysis**

Segments products based on demand variability and predictability.

**Service Level Optimisation**

Balances product availability against inventory holding costs.

The module aims to recommend appropriate stock levels and replenishment quantities for individual products.

### Module 4: Intelligent Replenishment Engine

The replenishment engine translates demand forecasts and inventory conditions into actionable recommendations.

Expected outputs:
- Products requiring immediate replenishment.
- Recommended reorder quantities.
- Estimated stockout risk.
- Inventory surplus identification.
- Suggested replenishment priorities.
- Inventory coverage and projected stock levels.

The system is designed to support replenishment decisions rather than execute purchase orders automatically.

### Module 5: Business Intelligence Dashboard

Develop an interactive dashboard to monitor demand, inventory, and supply chain performance.

**Proposed dashboard KPIs:**

| KPI | Purpose |
|---|---|
| Forecast Accuracy | Measures demand prediction performance |
| WAPE | Evaluates weighted forecasting error |
| Stockout Rate | Tracks product availability issues |
| Inventory Turnover | Measures inventory movement |
| Days of Inventory | Estimates inventory coverage |
| Reorder Alerts | Identifies replenishment requirements |
| Excess Inventory | Highlights potential overstocking |
| Service Level | Measures demand fulfilment |

The dashboard will help users identify operational problems and make data-backed decisions.

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualisation | Matplotlib, Plotly |
| Machine Learning | Scikit-learn, XGBoost |
| Forecasting | Statsmodels |
| Database | PostgreSQL |
| Query Language | SQL |
| Business Intelligence | Power BI |
| Interactive Application | Streamlit |
| Development Environment | Jupyter Notebook, VS Code |
| Version Control | Git, GitHub |

## 5. System Architecture

The proposed workflow follows this sequence:

```text
Historical Sales & Inventory Data
              |
              v
       Data Collection
              |
              v
    Data Cleaning & ETL
              |
              v
      PostgreSQL Database
              |
              v
    Exploratory Data Analysis
              |
              v
       Feature Engineering
              |
              v
      Demand Forecasting
              |
              v
    Inventory Optimisation
              |
              v
   Replenishment Recommendation
              |
              v
     Interactive Dashboard
              |
              v
       Business Decisions
```

## 6. Dataset & Data Sources

The project can use publicly available retail datasets and clearly labelled synthetic FMCG data to simulate realistic business scenarios.

Potential sources:

- [Kaggle Datasets](https://www.kaggle.com/datasets) – retail sales and demand data.
- [M5 Forecasting Dataset](https://www.kaggle.com/competitions/m5-forecasting-accuracy) – hierarchical retail demand forecasting.
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/) – retail transaction datasets.
- [Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail) – historical retail transactions.

Additional synthetic data may be generated for product categories, inventory levels, lead times, promotions, and replenishment records where the original dataset does not contain these fields.

**Note:** Synthetic data will be clearly distinguished from real-world observations. Dataset limitations and assumptions will be documented.

## 7. Model Evaluation

Forecasting models will be evaluated using multiple performance metrics.

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| WAPE | Weighted Absolute Percentage Error |
| Forecast Bias | Identifies systematic over- or under-forecasting |

Time-based train-test splitting and rolling validation will be used to avoid data leakage and simulate real-world forecasting conditions.

Inventory performance can additionally be evaluated using stockout rate, inventory turnover, holding cost, and service level.

## 8. Expected Business Impact

The proposed platform aims to deliver measurable improvements in:

- **Demand Planning:** More reliable product-level and regional demand estimates.
- **Inventory Management:** Better balance between excess stock and stock shortages.
- **Cost Optimisation:** Reduced unnecessary inventory holding and emergency replenishment.
- **Operational Efficiency:** Faster identification of products requiring attention.
- **Decision Intelligence:** Actionable recommendations supported by predictive analytics.

Actual improvements will be quantified through baseline comparisons and scenario-based evaluation rather than assumed in advance.

## 9. Project Structure

The repository is planned to follow this structure:

```text
FMCG-Demand-Forecasting/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── synthetic/
│
├── notebooks/
│   ├── 01_Data_Exploration.ipynb
│   ├── 02_Data_Preprocessing.ipynb
│   ├── 03_Feature_Engineering.ipynb
│   ├── 04_Demand_Forecasting.ipynb
│   └── 05_Inventory_Optimisation.ipynb
│
├── sql/
│   ├── schema.sql
│   ├── data_cleaning.sql
│   └── analytical_queries.sql
│
├── src/
│   ├── data_processing.py
│   ├── forecasting.py
│   ├── inventory_optimisation.py
│   └── replenishment.py
│
├── dashboard/
│   └── app.py
│
├── models/
├── reports/
├── requirements.txt
├── .gitignore
└── README.md
```

## 10. Installation & Setup

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/FMCG-Demand-Forecasting.git
cd FMCG-Demand-Forecasting
```

**Step 2: Create a virtual environment**

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

**Step 3: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Configure PostgreSQL**

Create a PostgreSQL database and configure the database connection using environment variables.

**Step 5: Run the application**

Once the dashboard module is implemented:

```bash
streamlit run dashboard/app.py
```

## 11. Development Roadmap

- [ ] Collect and understand FMCG retail datasets.
- [ ] Perform exploratory data analysis.
- [ ] Design PostgreSQL database schema.
- [ ] Build data cleaning and ETL pipelines.
- [ ] Perform demand pattern and seasonality analysis.
- [ ] Develop baseline forecasting models.
- [ ] Implement advanced time-series and ML models.
- [ ] Evaluate forecasting performance.
- [ ] Implement inventory optimisation algorithms.
- [ ] Develop replenishment recommendation engine.
- [ ] Build interactive Streamlit dashboard.
- [ ] Integrate database, forecasting, and dashboard modules.
- [ ] Test the platform using realistic business scenarios.
- [ ] Deploy the application.

## 12. Future Enhancements

- Real-time demand sensing using external signals.
- Weather and festival-based demand adjustment.
- Promotion uplift modelling.
- Multi-echelon inventory optimisation.
- Supplier lead-time uncertainty modelling.
- Automated model retraining and monitoring.
- Cloud-based deployment and API integration.

## 13. Skills Demonstrated

- Python for Data Analytics and Machine Learning.
- Time-Series Forecasting and Demand Prediction.
- PostgreSQL and Advanced SQL.
- Inventory and Supply Chain Optimisation.
- Feature Engineering and Predictive Modelling.
- Business Intelligence and KPI Dashboard Development.
- Data Engineering and ETL Pipeline Design.

## 14. Project Vision

The long-term vision is to develop a scalable FMCG supply chain intelligence solution that connects demand forecasting, inventory planning, and replenishment decisions within a unified analytical ecosystem.

By bridging the gap between machine learning predictions and practical supply chain operations, this project explores how data-driven intelligence can help FMCG businesses become more efficient, responsive, and resilient.

---

**Project Domain:** FMCG | Data Analytics | Artificial Intelligence | Demand Forecasting | Supply Chain Management

**Author:** Your Name

**GitHub:** [Your GitHub Profile](https://github.com/your-username)
