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
Make sure that the settings is correct if you encounter any issues running this codes block.
* Enable LOCAL_INFILE on server side: 
  * Find the configuration file: 'C:\ProgramData\MySQL\MySQL Server 8.0\my.ini', add 'local_infile=1' under section 'mysqld'.
  > * You can check whether the setting is updated by running: ```SHOW GLOBAL VARIABLES LIKE 'local_infile';```
* Enable LOCAL_INFILE in the connection settings if using a client application (I'm using MySQLWorkbench)
 * Go to Database -> Manage Connection -> Advanced -> Add 'others' box : ```OPT_LOCAL_INFILE=1```
* If problem incurred because of timeout, Edit -> Preference and increase timeout period under SQL Editor tab. 

Always remember to recheck the number of rows imported to avoid double import. 



