# Power BI End-to-End Data Modeling Portfolio Project ("Nightmare Data Model")

##  Project Overview
Transformed an unoptimized enterprise dataset containing chaotic relationships, non-standardized naming conventions, and conflicting table grains into a high-performance **Star Schema** inside Power BI.

This project focuses on the foundational architecture of Business Intelligence—ensuring reporting accuracy, optimal query performance, and strict data governance across core business operations (Orders, Invoices, Payments, Shipments, and Targets).

---

##  Data Model Architecture

![Data Model Schema](docs/data_model_schema.png)

### Key Modeling Principles Applied:
- **Star Schema Architecture:** Isolated Fact tables in the center surrounded by Dimensions; enforced strict 1-to-many ($1:N$) single-direction filter contexts.
- **Grain Verification:** Identified and aligned table grains across high-cardinality entities (e.g., separating customer contacts from customer master tables) to prevent row duplication and broken totals.
- **Data Governance & Standardization:** Pruned unused columns to optimize file memory footprint, unified fields in English, and standardized all tables/columns using `snake_case` naming standards (`dim_*`, `fact_*`).
- **DAX & Inactive Relationships:** Resolved active vs. inactive date relationships between `dim_date` and multiple transactional date keys using `USERELATIONSHIP`.
- **Security:** Configured Row-Level Security (RLS) using DAX filter expressions to restrict regional data access.

---

##  Tech Stack & Tools

- **Business Intelligence:** Power BI Desktop
- **ETL & Data Cleaning:** Power Query (M Language)
- **Data Modeling & Analytics:** DAX, Star Schema Design, Row-Level Security (RLS)

---

##  Results & Business Impact

- Successfully connected disconnected target tables (`fact_sales_targets`) to dimensions, restoring accurate month-over-month Target vs. Actual revenue slicing.
- Eliminated bidirectional cross-filtering overhead to ensure optimal report response times and seamless metric aggregation.