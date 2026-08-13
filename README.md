# PowerBI-Data-Modeling-ETL
Power BI Data Modeling and ETL Transformation Pipeline using Power Query, data cleaning, lookups, and star-schema relationships.
# Power BI Data Modeling & ETL Transformation Pipeline

## Project Overview

This project focuses on processing and transforming messy multi-table business data using **Microsoft Power BI** and **Power Query**. The objective was to clean, transform, model, and prepare the data for advanced business analysis.

## Objectives

* Import and process raw multi-table business data
* Clean and transform unorganized data using Power Query
* Remove null and unnecessary records
* Apply appropriate data types
* Perform lookup and merge operations
* Create relationships between tables
* Implement a structured data model with correct cardinality
* Prepare the dataset for further analysis and reporting

## Tools & Technologies

* Microsoft Power BI
* Power Query
* Data Modeling
* ETL
* Star Schema Concepts

## Data Transformation

The raw business dataset was transformed using Power Query. The main transformation activities included:

* Data cleaning
* Null/blank record handling
* Data type formatting
* Table merging
* Lookup operations
* Column expansion
* Data preparation for modeling

## Data Model

The project contains four main tables:

* **Customers_Raw** — Customer information
* **Orders_Raw** — Order information
* **OrderDetails_Raw** — Order-level product details
* **Products_Raw** — Product information

The model uses **Many-to-One (*:1)** relationships with **Single** cross-filter direction.

### Relationships

* `OrderDetails_Raw[OrderID]` → `Orders_Raw[OrderID]`
* `Orders_Raw[CustomerID]` → `Customers_Raw[CustomerID]`
* `OrderDetails_Raw[ProductID]` → `Products_Raw[ProductID]`

## Key Learning Outcomes

Through this project, I practiced:

* ETL data preparation
* Power Query transformations
* Data cleaning
* Lookup and merge operations
* Relational data modeling
* Cardinality and filter-direction configuration
* Preparing business data for analysis

## Project File

The main Power BI project file is:

Data_Modeling_ETL.pbix`

## Author

**Tayyaba Awan**

Computer Science Student | Power BI Intern
