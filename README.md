# Vendor Performance Analysis Project

A comprehensive data analysis project that examines vendor performance, sales patterns, and inventory management using Python and SQL.

## 📊 Project Overview

This project analyzes vendor sales data to provide insights into:

- Vendor performance and contribution analysis
- Profit margin comparisons between top and low-performing vendors
- Inventory turnover and unsold stock analysis
- Brand performance and pricing optimization opportunities
- Statistical testing for vendor performance differences

## 🗂️ Project Structure

```
data-analyst/
├── data/                           # CSV data files (gitignored)
│   ├── begin_inventory.csv
│   ├── end_inventory.csv
│   ├── purchase_prices.csv
│   ├── purchases.csv
│   ├── sales.csv
│   └── vendor_invoice.csv
├── logs/                           # Log files (gitignored)
├── exploratory_data_analysis.ipynb # Initial data exploration
├── vendor_performance_analysis.ipynb # Main analysis notebook
├── ingestion_db.py                 # Data ingestion script
├── get_vendor_summary.py           # Vendor summary generation
├── inventory.db                    # SQLite database (gitignored)
├── requirements.txt                # Python dependencies
└── README.md                       # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- Virtual environment (recommended)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/AakarshanSingh/data-analysis-project.git
   cd data-analysis-project
   ```

2. **Set up virtual environment**

   ```bash
   python -m venv .venv
   .venv\Scripts\activate  # Windows
   # or
   source .venv/bin/activate  # Linux/Mac
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Download and prepare data**

   - Download the dataset from: [Google Drive Dataset](https://drive.google.com/drive/folders/19HYf7L2-VdJi_T5iws39RJlGbGNCB5k_?usp=sharing)
   - Extract and place CSV files in the `data/` directory
   - Ensure you have the required data files listed in the project structure

5. **Set up database**
   ```bash
   python ingestion_db.py
   python get_vendor_summary.py
   ```

## 📈 Analysis Components

### 1. Data Ingestion (`ingestion_db.py`)

- Loads CSV files into SQLite database
- Handles data type conversions and cleaning
- Logs ingestion process

### 2. Vendor Summary Generation (`get_vendor_summary.py`)

- Creates comprehensive vendor performance summary
- Joins multiple data sources (purchases, sales, invoices)
- Calculates key performance metrics:
  - Gross profit and profit margins
  - Stock turnover ratios
  - Sales-to-purchase ratios

### 3. Exploratory Data Analysis (`exploratory_data_analysis.ipynb`)

- Initial data exploration and understanding
- Data quality assessment
- Schema validation and relationship mapping

### 4. Vendor Performance Analysis (`vendor_performance_analysis.ipynb`)

- **Statistical Analysis**: Distribution analysis, correlation matrices
- **Vendor Contribution**: Pareto analysis of vendor contributions
- **Performance Comparison**: Top vs. low performer analysis
- **Inventory Analysis**: Unsold inventory valuation
- **Pricing Analysis**: Bulk purchasing impact on unit prices
- **Statistical Testing**: T-tests for performance differences

## 📊 Key Insights & Visualizations

### Vendor Analysis

- **Top 10 Vendors by Sales**: Horizontal bar charts with formatted currency values
- **Vendor Contribution**: Pareto charts showing cumulative contribution
- **Purchase Contribution**: Donut charts with percentage breakdowns

### Performance Metrics

- **Profit Margin Analysis**: Comparison between high and low performers
- **Confidence Intervals**: Statistical comparison of vendor groups
- **Stock Turnover**: Identification of slow-moving inventory

### Brand Analysis

- **Brand Performance**: Scatter plots for sales vs. profit margins
- **Target Brands**: Identification of high-margin, low-sales opportunities
- **Order Size Impact**: Bulk purchasing analysis

## 🔧 Key Features

### Data Processing

- Automated data ingestion from CSV files
- Data cleaning and validation
- SQLite database integration with optimized queries

### Statistical Analysis

- Confidence interval calculations
- Welch's t-test for group comparisons
- Correlation analysis and distribution visualization

### Visualization

- Interactive matplotlib and seaborn plots
- Currency formatting for financial data
- Professional chart styling with proper legends

### Performance Metrics

- **Gross Profit**: Revenue - Cost calculations
- **Profit Margin**: Percentage profitability analysis
- **Stock Turnover**: Inventory efficiency metrics
- **Purchase Contribution**: Vendor importance analysis

## 📋 Requirements

See `requirements.txt` for full dependency list:

- pandas: Data manipulation and analysis
- numpy: Numerical computations
- matplotlib: Data visualization
- seaborn: Statistical data visualization
- sqlalchemy: Database ORM
- scipy: Statistical functions

## 🗃️ Database Schema

The project uses SQLite with the following key tables:

- `purchases`: Vendor purchase data
- `sales`: Product sales information
- `vendor_invoice`: Invoice and freight data
- `purchase_prices`: Product pricing information
- `vendor_sales_summary`: Aggregated performance metrics

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Contact

- **Author**: Aakarshan Singh
- **GitHub**: [@AakarshanSingh](https://github.com/AakarshanSingh)
- **Project**: [data-analysis-project](https://github.com/AakarshanSingh/data-analysis-project)

## 🙏 Acknowledgments

- Data analysis techniques inspired by industry best practices
- Statistical methods following academic standards
- Visualization guidelines from data science community

---

_Last updated: August 2025_
