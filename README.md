# Scalable Olist Data Pipeline — Data Processing & Analytics

An end-to-end data engineering project focused on ingesting, transforming, and loading Brazilian Olist e-commerce datasets into a structured database for SQL analytics and downstream business intelligence.

## Project Overview

E-commerce platforms generate large volumes of data across orders, customers, payments, products, sellers, and customer reviews. Transforming this raw data into a consistent analytical structure is essential for understanding business performance and customer behavior.

This project implements a data processing pipeline using the Olist e-commerce dataset. It demonstrates the core stages of data engineering: source ingestion, data cleaning, transformation, database integration, and analytical query development.

The objective is to convert raw CSV files into structured, analysis-ready datasets that can support reporting, business intelligence, and future data-driven applications.

## Project Objectives

- Ingest multiple related e-commerce datasets from CSV files.
- Clean and transform raw data for analytical use.
- Maintain schema consistency across datasets.
- Handle missing values and data quality issues.
- Load processed data into a database or analytical storage layer.
- Establish relationships between business entities.
- Develop SQL queries for business and operational analysis.
- Prepare a foundation for dashboarding and advanced analytics.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, PySpark where implemented |
| Data Source | Olist Brazilian E-commerce Dataset |
| Database | SQL-compatible database |
| Query Language | SQL |
| Development Environment | Jupyter Notebook |
| Architecture Documentation | Excalidraw |

## Pipeline Architecture

The pipeline follows a structured data processing workflow.

```mermaid
flowchart TD
    A["Raw Olist CSV Files"] --> B["Data Ingestion"]
    B --> C["Schema Validation"]
    C --> D["Data Cleaning"]
    D --> E["Data Transformation"]
    E --> F["Database Loading"]
    F --> G["Relational Data Modeling"]
    G --> H["SQL Analytics"]
    H --> I["Business Intelligence"]
```

The architecture separates raw data ingestion from transformation and analytical processing, making the workflow easier to understand, maintain, and extend.

For a detailed visual representation, refer to the architecture diagram included in the repository.

## Dataset

The project uses the Olist Brazilian E-commerce Dataset, which contains information about an online marketplace operating in Brazil.

The dataset includes multiple business entities, such as:

- Customers
- Orders
- Order items
- Payments
- Products
- Sellers
- Product categories
- Customer reviews
- Geolocation records

These datasets can be connected through identifiers and relationships to support integrated analysis of the e-commerce business.

## Data Engineering Workflow

### 1. Data Ingestion

The ingestion notebook reads the raw Olist CSV datasets and prepares them for processing.

The workflow includes:

- Loading source files into Python
- Inspecting dataset structure
- Identifying column types
- Understanding relationships between tables
- Preparing datasets for transformation

Primary implementation:

`DataIngestionToDB.ipynb`

### 2. Data Cleaning and Transformation

The ETL process prepares raw datasets for reliable analytical use.

Key transformation activities include:

- Handling missing and inconsistent values
- Standardizing column names and data types
- Identifying duplicate records
- Validating identifiers and relationships
- Preparing structured datasets for database loading

These transformations improve data consistency and reduce issues during downstream SQL analysis.

### 3. Database Integration

The processed datasets are loaded into a database or analytical storage environment.

Database integration supports:

- Structured storage of business entities
- Relational joins across datasets
- Reusable analytical queries
- Efficient access to transformed data

The destination database and loading configuration should be specified according to the implementation used in the notebook.

### 4. SQL Analytics

SQL scripts are used to explore the processed datasets and derive business insights.

Example analytical use cases include:

- Order volume and sales trends
- Customer purchasing behavior
- Payment distribution and transaction analysis
- Product and category performance
- Seller performance
- Customer review analysis
- Order delivery and fulfillment trends

The SQL layer demonstrates how engineered datasets can be used for business intelligence and reporting.

## Repository Structure

```text
.
├── Architecture Diagram.excalidraw
├── DataIngestionToDB.ipynb
├── sql code
├── image.png
├── olist_*.csv
└── README.md
```

### Repository Files

| File | Description |
|---|---|
| `Architecture Diagram.excalidraw` | Visual representation of the data pipeline |
| `DataIngestionToDB.ipynb` | Notebook for ingestion, transformation, and database loading |
| `sql code` | SQL scripts for analytical queries |
| `image.png` | Supporting project visual or data snapshot |
| `olist_*.csv` | Raw Olist source datasets |
| `README.md` | Project documentation |

## Getting Started

### Prerequisites

- Python 3.8 or later
- Jupyter Notebook or JupyterLab
- Pandas
- A compatible database, if database loading is part of the workflow
- Database connection configuration

### 1. Clone the Repository

```bash
git clone https://github.com/halcyron/Portfolio.git
cd Portfolio
```

### 2. Create a Python Environment

```bash
python -m venv .venv
```

Activate the environment.

**macOS / Linux**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

Install the packages required by the notebook.

```bash
pip install pandas jupyter sqlalchemy
```

Install the appropriate database driver if required by your database configuration.

### 4. Run the Ingestion Notebook

Start Jupyter:

```bash
jupyter notebook
```

Open `DataIngestionToDB.ipynb` and execute the cells in sequence.

Ensure that the raw Olist CSV files are available at the paths expected by the notebook.

### 5. Execute SQL Analytics

Open the SQL script included in the repository and execute the queries against the configured database.

Use the resulting tables and views for further analysis or visualization.

## Analytical Use Cases

The processed datasets can support several business intelligence applications.

### Sales and Order Analytics
Analyze order volume, revenue trends, and purchasing patterns.

### Customer Analytics
Explore customer distribution, repeat purchases, and geographic patterns.

### Product Analytics
Evaluate product categories, item performance, and marketplace activity.

### Payment Analytics
Understand payment methods, installment patterns, and transaction behavior.

### Operational Analytics
Study order status, delivery performance, and customer review trends.

## Future Enhancements

- Migrate large-scale processing to PySpark.
- Implement a Bronze, Silver, and Gold data architecture.
- Add automated data quality checks.
- Introduce incremental data ingestion.
- Orchestrate workflows using Apache Airflow.
- Integrate cloud storage and managed data platforms.
- Build interactive dashboards using Power BI.
- Add pipeline monitoring, logging, and data lineage.
- Develop analytical data models for reporting.

## Key Learnings

This project demonstrates practical concepts in data engineering and analytics:

- Working with multi-table datasets
- Building ingestion and transformation workflows
- Handling data quality and schema consistency
- Integrating Python-based processing with SQL databases
- Understanding relational data modeling
- Preparing datasets for business intelligence
- Documenting data pipeline architecture

## Author

**Abhik**

Computer Science Engineering | Data Engineering | Data Analytics

GitHub: [@halcyron](https://github.com/halcyron)

---

This project demonstrates the fundamentals of building a structured e-commerce data pipeline, transforming raw marketplace data into reliable datasets for analytical querying and business intelligence.
