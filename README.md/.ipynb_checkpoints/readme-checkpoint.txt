# E-commerce Sales Data Analysis

This project analyzes real-world e-commerce transaction data to uncover sales trends, customer purchase patterns, product performance indicators, and pricing insights. It demonstrates end-to-end Data Analytics and visualization skills using Python, Pandas, Matplotlib, Seaborn, and SQL.

## 📊 Key Objectives
- Identify best-selling product categories and top revenue contributors.
- Understand country-wise sales distribution and market demand.
- Analyze monthly sales trends to detect seasonal​ patterns.
- Explore the relationship between unit price and quantity sold using regression.

## 🛠️ Tech Stack
| Category | Tools Used |
|---------|------------|
| Data Handling | Python, Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn (Linear Regression) |
| Database & Querying | SQLite & SQL |
| Notebook Environment | Jupyter Notebook |

## 📂 Dataset Format
Dataset is expected to contain the following columns:
`InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country`

## 🔍 Analysis Performed
- Data Cleaning (handling missing values, removing returns, converting data types)
- Feature Engineering (`TotalPrice = Quantity * UnitPrice`)
- Product-level and Country-level Sales Analysis
- Time-series Trend Analysis (Month-wise revenue trends)
- Regression Model: *UnitPrice vs Quantity Sold* (Demand Sensitivity)

## 📈 Visual Insights (Saved in /images)
| Chart | Insight |
|------|---------|
| **Top 10 Selling Products** | Identifies most frequently purchased products. |
| **Top Revenue Products** | Highlights items contributing the highest earnings. |
| **Country-wise Sales Distribution** | Reveals major target markets. |
| **Monthly Sales Trend** | Helps detect seasonal demand fluctuations. |

## 🤖 Regression Model (Price vs Quantity)
A simple linear regression model was used to test the relationship between pricing and demand elasticity.  
**Result:** Higher prices correlate with lower quantities purchased → negative demand slope.

## 📥 How to Run
```bash
git clone https://github.com/yourusername/ecommerce-sales-analysis.git
cd ecommerce-sales-analysis
jupyter notebook
