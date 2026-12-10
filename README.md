# NeoBank Databricks Pipeline

NeoBank is a banking analytics project built on Azure Databricks. It ingests customer, account, and transaction data from Azure SQL Server and reads credit bureau and payment gateway CSV files with Databricks Auto Loader. A metadata-driven Bronze, Silver, and Gold pipeline prepares the data for a Databricks dashboard and sends an optional email summarizing the pipeline run.

**Stack:** Azure Databricks, PySpark, SQL, Delta Lake, Unity Catalog, Azure SQL Server, JDBC, Databricks Auto Loader, and Databricks Jobs.

## Architecture

```mermaid
flowchart TD
    SQL["Azure SQL Server"] -->|JDBC| Bronze["Bronze · Raw Delta tables"]
    CSV["CSV files in a Unity Catalog volume"] -->|Auto Loader| Bronze
    Bronze --> Silver["Silver · Cleaned and incremental data"]
    Silver --> Gold["Gold · Banking analytics tables"]
    Gold --> Dashboard["Databricks dashboard"]
    Gold --> Email["Pipeline summary email"]
```

The metadata tables define which sources to process and how to load them. The pipeline tracks run status and watermarks for incremental processing. Auto Loader uses an available-now trigger to process newly available files during a job run.

## Repository structure

| Directory | Contents |
| --- | --- |
| [00_Source_Files](00_Source_Files) | SQL Server source table definitions |
| [01_Setup_Metadata](01_Setup_Metadata) | Unity Catalog setup, metadata tables, and validation queries |
| [02_Source_to_Silver](02_Source_to_Silver) | Secret scope setup, metadata lookup, source ingestion, and Silver processing |
| [03_Silver_to_Gold](03_Silver_to_Gold) | Gold driver and analytical transformations |
| [04_Email_Notification](04_Email_Notification) | Pipeline run summary and SMTP email notebook |
| [05_Dashboard](05_Dashboard) | Importable Databricks dashboard definition |

## Gold outputs

| Table | Purpose |
| --- | --- |
| `daily_bank_kpi` | Daily banking and transaction KPIs |
| `customer_360` | Customer-level view combining banking activity and credit information |
| `branch_performance` | Branch-level performance metrics |
| `risk_customer_summary` | Customer risk reporting |
| `transaction_channel_summary` | Transaction activity by channel |

## Databricks dashboard screenshots

### Executive Dashboard

![Executive Dashboard KPI cards](05_Dashboard/screenshots/executive-dashboard.webp)

### Customer Insights

![Customer segment and risk grade distributions](05_Dashboard/screenshots/customer-insights.webp)

### Branch Performance

![Deposits, customer counts, and transaction amounts by branch](05_Dashboard/screenshots/branch-performance.webp)

### Payment Gateway Performance

![Successful and failed transactions by gateway, and transaction volume by device](05_Dashboard/screenshots/payment-gateway-performance.webp)

## Run the project

1. Import the repository into a Unity Catalog-enabled Databricks workspace. Use compute with access to your Azure SQL Server and the required catalog and volume permissions.
2. Run the [source schema script](00_Source_Files/01_SQL_Server/01_Create_Tables.sql) in SQL Server and load your own test records. The banking seed data and CSV datasets are excluded from this public repository.
3. Run the [metadata setup script](01_Setup_Metadata/01_Setup_Metadata.sql) in Databricks, then use the [metadata validation queries](01_Setup_Metadata/02_Check_Metadata.sql) to check the configuration. Place your test CSVs in the Unity Catalog volume paths configured in the metadata.
4. Configure the `banking-scope` Databricks secret scope and store your SQL Server connection settings under `sqlserver-connection-json`. Use the [secret scope notebook](02_Source_to_Silver/00_Setup_Secret_Scope.py) as a reference.
5. Create a Databricks job that reads the table list and its parameters, runs Bronze and Silver processing for the configured tables, and then invokes the Gold driver. Pass the run ID and upstream metadata to the notebook parameters.
6. Import the [dashboard definition](05_Dashboard/NeoBank_Dashboard.lvdash.json), select a SQL warehouse with access to the Gold tables, and verify the dashboard datasets. For optional email notifications, configure the sender and recipient in the [email notebook](04_Email_Notification/01_Send_Email.py) and store the SMTP app password under the `gmail_api_key` secret.
