# PROCUREMENT INTELLIGENCE DASHBOARD

## Project Overview 

The Procurement Intelligence Dashboard is a Power BI reporting solution developed to analyse procurement operations, purchase order performance, supplier performance, inventory risk, and invoice reconciliation.

Using synthetically generated datasets, the project demonstrates how data from multiple sources can be consolidated, transformed, and modelled to support procurement monitoring, performance analysis, and inventory risk assessment.

## Project Objectives 

- Consolidate purchase orders, suppliers, inventory, goods receipts, and invoices from multiple source files.
- Transform and prepare datasets using Google BigQuery and Power Query.
- Develop a dimensional data model using fact and dimension tables. 
- Analyse procurement performance across procurement activities.
- Present procurement analysis through interactive Power BI reports.

## Data Sources 

The project uses synthetically generated data created with AI for demonstration and analytical purposes.

The source datasets are provided as Excel files and cover:
- Purchase Orders
- Suppliers
- Inventory
- Goods Receipts
- Invoices

The source data was transformed and prepared in Google BigQuery before being used in the Power BI semantic model.
The transformed datasets are provided as CSV files and cover:
- `purchase_order_master`
- `suppliers_master`
- `inventory_master`
- `goods_receipt_master`
- `invoices_master`

## Tools and Technologies

- Microsoft Power BI
- Power Query (M) 
- DAX 
- Power BI Project format (PBIP) 
- Git and GitHub
- Google BigQuery (SQL)

## Data Model

The semantic model follows a dimensional modelling approach, separating transactional data from descriptive attributes.

Fact Tables
- Fact PurchaseOrders
- Fact Invoice
- Fact Inventory
- Fact GoodsReceipt

Dimension Tables
- Dim MaterialCode
- Dim PurchaseOrders
- Dim Site
- Dim Suppliers
- Dim Warehouse
- Date

## Repository Structure

- `Dataset/` – Contains two folders:
  - `Raw Files/` – Original synthetically generated Excel source files.
  - `Transformed Files/` – CSV master datasets produced through SQL transformations in Google BigQuery.
- `Procurement Intelligence Dashboard.Report/` – Power BI report definition, pages, bookmarks, and visual configurations.
- `Procurement Intelligence Dashboard.SemanticModel/` – Semantic model definitions, tables, relationships, and Power Query expressions.
- `*.pbip` – Power BI project file.
- `Procurement Intelligence Screenshot.png` – Report preview.

## Setup and Refresh 

1. Clone or download the repository.
2. Open the `.pbip` file using Power BI Desktop.
3. Ensure you have access to the Google BigQuery project and dataset used by the report.
4. Configure Google BigQuery authentication if required.
5. Refresh the semantic model to retrieve the prepared reporting tables from BigQuery.

The CSV files in `Dataset/Transformed Files/` are provided as copies of the transformed datasets for reference and alternative data access.

## Report Preview

![Procurement Intelligence Dashboard](./Procurement%20Intelligence%20Screenshot.png)
