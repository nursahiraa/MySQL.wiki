## Get table structure in command line

```sql
SELECT sql 
FROM sqlite_master 
WHERE tbl_name = 'Customers';
```

#### Example Result
```
CREATE TABLE Customers (
CustomerID INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
CustomerName NVARCHAR(255),
ContactName NVARCHAR(255),
Address NVARCHAR(255),
City NVARCHAR(255),
PostalCode NVARCHAR(255),
Country NVARCHAR(255))
```

## References:
1. https://database.guide/4-ways-to-get-information-about-a-tables-structure-in-sqlite/