# Atifa T. Shaikh

Final-year B.Tech student in Computer Science and Engineering at Vishwakarma Institute of Technology, Pune (CGPA 8.75/10). I'm interested in data engineering roles, particularly building pipelines that ingest, validate and reconcile real-world records.

## Projects

**Ledger Reconciliation Pipeline** · [Repository](https://github.com/ShaikhAtifa/Ledger_bank_Reconciliation_)
Ingests a payment ledger and a bank statement, validates each row, reconciles the two, and loads a star schema into SQLite. Reruns do not duplicate data, each run is logged, and quality checks run on every load. Gaps are classified as duplicate, orphaned refund, timing lag, rounding or unexplained, and the impacts sum to the month-end variance. Six tests pass.

*Python, pandas, SQL, SQLite, pytest*

**Liquefaction Tank Data Cleaning** · [Repository](https://github.com/ShaikhAtifa/Liquefaction-Tank-DataCleaning)
A repeatable cleaning pipeline for a messy engineering spreadsheet. It parses inconsistent labels, removes blank and repeated rows, flags suspect values for review rather than deleting them, and logs every change. It reduced 124 raw rows to 102 valid rows and writes a quality report.

*Python, pandas, openpyxl*

**Job Application Tracker** · [Repository](https://github.com/ShaikhAtifa/Job-Tracker)
A web application for tracking job applications. The backend is layered and validates input, records status history, and runs tests in continuous integration.

*React, SQLite, Zod*

## Skills

- **Languages:** Python, SQL
- **Data:** pandas, data cleaning, data validation, reconciliation, dimensional modelling, query plans
- **Databases:** SQLite
- **Tools:** Git, GitHub, pytest

## Education

B.Tech, Computer Science and Engineering, Vishwakarma Institute of Technology, Pune


## Contact

[Email](mailto:atifa.azizuddin@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shaikhatifa/)