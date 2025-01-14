# Welcome to the data_analysis_project wiki!

What technical skills I have learnt working on this project:

## 1. Python

## 2. MySQL
With a big dataset such as transactions_data with 13 millions rows, importing with Table Data Import Wizard is impossible because it creates a statement for each row that needs to import and becomes extremely slow and inefficient.
Using MySQL command is much better:
```sql
LOAD DATA LOCAL INFILE 'C:/ProgramData/MySQL/MySQL Server 8.0/Uploads/transactions_data.csv'
INTO TABLE transactions_data
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES;
```


