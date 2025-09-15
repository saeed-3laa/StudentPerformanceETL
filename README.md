This project implements a full ETL (Extract, Transform, Load) pipeline for student performance data.
It extracts data from CSV, JSON, and SQLite sources, transforms it by creating dimension tables (students, courses, dates) 
and a fact table (student performance), and loads it into a SQL Server database. 

The schema follows a star schema design suitable for analytical queries and business intelligence dashboards.
