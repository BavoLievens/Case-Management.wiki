Repo consists of .pbix and ERD in .pdf format representing a simplified case management tool for logging vehicle repairs for internal use. Some metrics based on a starschema that are included are:
- Relationship between resolution time of a repair and expertise of technician and type of problem.
- Relationship between resolution time and vehicle brand.
- Histogram of cases
- Financial information divided by brand and type of problem
- KPI metrics


Database based on the ERD is made in PostgreSQL.

Scope of the project is limited because of time constraints, e.g. invoice consists of only one entity instead of more general approaches including invoice_details, invoice_cost_dept, etc...

Tools used:
- Power BI for report building
- Vertabelo for ERD creation
- PostgreSQL
- Chatgpt4 and mockaroo to create dummy data 
