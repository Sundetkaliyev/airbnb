# Airbnb Data Platform

## 1. Overview

Airbnb Data Platform is an end-to-end Data Engineering project designed to collect, transform, and analyze Airbnb data. The project demonstrates a modern data pipeline architecture, from raw files to a business-facing dashboard. Its goal is to turn raw data into reliable, analytics-ready datasets for business intelligence and reporting.

**Planned stack:** Python, SQL, PostgreSQL, Apache Spark, Apache Airflow, Tableau.

## 2. Data Source

The project uses publicly available datasets from [Inside Airbnb](https://insideairbnb.com/). Please check the license terms on the Inside Airbnb website before reusing the data.

Three datasets are used:

- **listings** – information about Airbnb properties, including prices, locations, room types, and availability.
- **calendar** – daily availability and pricing information for each listing.
- **reviews** – guest reviews, including review dates and listing identifiers.

Instructions for downloading the data will be added in the ingestion module.

## 3. Architecture

The project follows a Medallion Architecture consisting of three layers:

- **Bronze** – stores raw data collected from Inside Airbnb without significant transformations.
- **Silver** – cleans, validates, standardizes, and transforms raw data into structured datasets.
- **Gold** – provides business-ready datasets optimized for analytics, reporting, and visualization.

## 4. Project Structure

```text
airbnb/
├── src/          # Python source code for data ingestion and processing
├── sql/          # SQL scripts for database operations and transformations
├── tests/        # Data quality and pipeline validation tests
├── docs/         # Project documentation and architecture diagrams
├── .gitignore    # Files and directories excluded from version control
└── README.md     # Project overview and documentation
```

The `data/` directory is intentionally excluded from the Git repository because raw and processed datasets can be large. Data files are stored locally and managed separately to keep the repository lightweight and maintainable.