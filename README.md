# Supply Chain Intelligence Platform

An end-to-end supply chain data integration, analytics and advanced
planning platform built using the AdventureWorks manufacturing dataset.

## Business Objective

Develop an integrated data platform that enables supply chain planners
to monitor operational performance, identify material shortages,
forecast demand and optimize production planning.

## Business Problems

- Limited visibility across disconnected enterprise systems
- Inventory shortages and excess inventory
- Supplier delivery delays
- Manufacturing capacity constraints
- Inefficient demand forecasting
- Manual reporting and exception management

## Project Scope

- Enterprise data integration
- ETL pipeline development
- Data warehousing and dimensional modeling
- Procurement and supplier analytics
- Inventory management
- Manufacturing performance analysis
- Demand forecasting
- Material Requirements Planning (MRP)
- Supply and capacity planning
- Workflow automation
- Business intelligence dashboards

## Planned Technology Stack

| Technology | Purpose |
|---|---|
| Oracle Database | Procurement and inventory management |
| PostgreSQL | Sales and customer data |
| Python | Data processing and automation |
| Apache Airflow | ETL pipeline orchestration |
| dbt Core | Data transformation and testing |
| Snowflake | Cloud data warehousing |
| DuckDB | Local analytical warehouse |
| Tableau | Business intelligence and visualization |
| FastAPI | Manufacturing system simulation |
| Scikit-learn | Machine learning and forecasting |
| Google OR-Tools | Production optimization |
| Docker | Containerization |
| Git and GitHub | Version control |

## Data Sources

### Primary Dataset

[Microsoft AdventureWorks OLTP](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/adventure-works)

AdventureWorks is a fictional multinational bicycle manufacturing
company developed by Microsoft as a sample relational database.
It contains interconnected business data covering sales, procurement,
inventory, manufacturing, purchasing and customer management.

### Dataset References

| Resource | Description |
|---|---|
| [Official Documentation](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure) | Microsoft dataset documentation and installation instructions |
| [Original Dataset](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/adventure-works/oltp-install-script) | Original OLTP database scripts and source data |
| [PostgreSQL Adaptation](https://github.com/lorint/AdventureWorks-for-Postgres) | PostgreSQL-compatible implementation |
| [Database Releases](https://github.com/microsoft/sql-server-samples/releases/tag/adventureworks) | Downloadable database backups and installation files |

### Supplementary Data

Additional synthetic datasets will be generated to simulate:

- Manufacturing capacity
- Supplier delivery delays
- Inventory reservations
- Production schedules
- Customer delivery tracking

These datasets will be explicitly identified as synthetic and
maintained separately from the original AdventureWorks records.

## Project Status

In development.

- [x] Business requirements and process mapping
- [ ] Development environment setup
- [ ] Database implementation
- [ ] Data integration
- [ ] Data warehousing
- [ ] Advanced analytics
- [ ] Supply chain planning
- [ ] Dashboard development
- [ ] Testing and deployment