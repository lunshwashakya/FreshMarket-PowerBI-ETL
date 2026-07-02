# FreshMarket Australia - Power BI ETL Pipeline
## Project Overview
Built a comprehensive ETL pipeline for FreshMarket Australia, a 50-store grocery chain, integrating 5 data sources
into a unified analytics platform.
## Business Context
**Industry:** Australian Grocery Retail
**Challenge:** Data scattered across SQL Server, CSV exports, Excel budgets, SharePoint campaigns, and
supplier APIs
**Solution:** Power Query ETL pipeline with medallion architecture (Bronze ³ Silver ³ Gold)
## Technical Implementation
### Data Sources
- **SQL Server:** 5 dimension tables (Stores, Products, Customers, Channels, Dates)
- **CSV:** Daily POS transactions (10,000 records with quality issues)
- **Excel:** Finance budgets & forecasts (FY2024)
- **SharePoint:** 6 marketing campaign files (548 records)
- **Web API:** Supplier product catalogue (JSON, 100 products)
