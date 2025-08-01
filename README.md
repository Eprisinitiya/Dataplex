# Dataplex Data Warehouse and Analytics Project

## 📋 Overview
Dataplex is a comprehensive data warehousing and analytics solution that demonstrates modern data engineering best practices. This project consolidates data from multiple source systems (ERP and CRM) into a structured data warehouse, enabling powerful analytics and business intelligence capabilities.

The solution follows a traditional medallion architecture pattern with Bronze, Silver, and Gold layers, ensuring data quality, governance, and optimal performance for analytical workloads.

## 🏗️ Architecture

![High Level Architecture](docs/architecture-diagram.png)

### Architecture Components

| Layer | Purpose | Data State | Technologies |
|-------|---------|------------|--------------|
| **Sources** | Raw data ingestion | CSV files from ERP & CRM | File-based ingestion |
| **Bronze Layer** | Raw data storage | Unprocessed, historical record | SQL Server Tables |
| **Silver Layer** | Clean & standardized data | Quality-assured, transformed | SQL Server Tables |
| **Gold Layer** | Business-ready data | Aggregated, optimized views | SQL Server Views |
| **Consume** | Analytics & reporting | Insights & visualizations | BI Tools, SQL Queries, ML |

## 🎯 Project Objectives

### Data Engineering Goals
- **Consolidation**: Integrate ERP and CRM data sources into a unified data model
- **Quality Assurance**: Implement robust data cleansing and validation processes
- **Performance**: Design optimized data structures for analytical queries
- **Documentation**: Provide comprehensive data model documentation

### Analytics Goals
- **Customer Insights**: Analyze customer behavior patterns and segmentation
- **Sales Analytics**: Track sales trends, performance metrics, and forecasting
- **Product Performance**: Evaluate product success metrics and optimization opportunities

## 🚀 Getting Started

### Prerequisites

- **SQL Server 2019+** (or SQL Server Express)
- **SQL Server Management Studio (SSMS)** or **Azure Data Studio**
- **PowerShell** (for automation scripts)
- **Git** for version control

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Eprisinitiya/Dataplex.git
   ```

2. **Set up the database**
   ```sql
   -- Run in SSMS or Azure Data Studio
   CREATE DATABASE DataplexDW;
   USE DataplexDW;
   ```

3. **Execute setup scripts**
   ```bash
   # Run the setup script
   .\scripts\setup-database.ps1
   ```

4. **Load sample data**
   ```bash
   # Import CSV files to Bronze layer
   .\scripts\import-data.ps1
   ```

## 📁 Project Structure 

```
dataplex-warehouse/
├── README.md
├── LICENSE
├── docs/
│   ├── architecture-diagram.png
│   ├── data-model.md
│   └── user-guide.md
├── data/
│   ├── crm/
│   │   └── crm_data.csv
│   └── erp/
│       └── erp_data.csv
├── sql/
│   ├── bronze/
│   │   ├── 01_create_bronze_tables.sql
│   │   └── 02_load_bronze_data.sql
│   ├── silver/
│   │   ├── 01_create_silver_tables.sql
│   │   └── 02_transform_to_silver.sql
│   ├── gold/
│   │   ├── 01_create_gold_views.sql
│   │   └── 02_business_metrics.sql
│   └── analytics/
│       ├── customer_analysis.sql
│       ├── sales_trends.sql
│       └── product_performance.sql
├── scripts/
│   ├── setup-database.ps1
│   ├── import-data.ps1
│   └── run-etl.ps1
└── tests/
    ├── data_quality_tests.sql
    └── performance_tests.sql
```

## 🔄 Data Pipeline

### 1. Bronze Layer (Raw Data)
- **Purpose**: Store raw, unprocessed data from source systems
- **Data Sources**: 
  - ERP system data (CSV format)
  - CRM system data (CSV format)
- **Operations**: Data ingestion, basic structure validation
- **Retention**: Complete historical record

### 2. Silver Layer (Clean Data)
- **Purpose**: Cleansed, standardized, and validated data
- **Operations**: 
  - Data type standardization
  - Null value handling
  - Duplicate removal
  - Data validation rules
- **Quality Checks**: Automated data quality assessments

### 3. Gold Layer (Business Ready)
- **Purpose**: Aggregated, business-optimized data views
- **Features**:
  - Pre-calculated metrics
  - Dimension modeling
  - Performance optimizations
- **Consumers**: BI tools, analytics applications, reporting

## 📊 Analytics Capabilities

### Customer Analytics
- Customer segmentation analysis
- Lifetime value calculations
- Churn prediction indicators
- Purchase behavior patterns

### Sales Analytics
- Revenue trends and forecasting
- Sales performance by region/product
- Seasonal analysis
- Goal vs. actual performance

### Product Performance
- Product profitability analysis
- Inventory turnover metrics
- Cross-selling opportunities
- Product lifecycle insights

## 🛠️ Usage Examples

### Basic Data Exploration
```sql
-- Customer overview
SELECT 
    customer_segment,
    COUNT(*) as customer_count,
    AVG(lifetime_value) as avg_ltv
FROM gold.dim_customers
GROUP BY customer_segment;
```

### Sales Trend Analysis
```sql
-- Monthly sales trends
SELECT 
    YEAR(order_date) as year,
    MONTH(order_date) as month,
    SUM(total_amount) as monthly_revenue
FROM gold.fact_sales
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY year, month;
```

### Product Performance
```sql
-- Top performing products
SELECT TOP 10
    product_name,
    SUM(quantity_sold) as total_quantity,
    SUM(revenue) as total_revenue
FROM gold.product_performance_summary
ORDER BY total_revenue DESC;
```

## 🧪 Testing

### Data Quality Tests
```bash
# Run data quality validation
.\tests\run-quality-tests.ps1
```

### Performance Tests
```bash
# Execute performance benchmarks
.\tests\run-performance-tests.ps1
```



## 📋 Roadmap

- [ ] **Phase 1**: Core data warehouse implementation ✅
- [ ] **Phase 2**: Advanced analytics and ML integration
- [ ] **Phase 3**: Real-time data streaming capabilities
- [ ] **Phase 4**: Cloud migration (Azure/AWS)
- [ ] **Phase 5**: Self-service BI portal

## 🐛 Known Issues

- Initial data load may take 15-20 minutes for large datasets
- Some analytical queries require index optimization for better performance


## 📄 License

This project is licensed under the MIT License.
Copyright (c) 2025 Mohit Kumar