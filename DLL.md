## Create new table

```sql
CREATE TABLE Class (
ClassID VARCHAR (5),
Description VARCHAR (30),
StartDate DATE,
ClassTime TIME,
NoOfSessions INT,
AdultsOnly VARCHAR(5),
PRIMARY KEY (ClassID)
);
```

## Drop table
```sql
DROP TABLE table_name;
```

## Shows The Table Structure In Table 
```sql
desc Customers;
``` 

## Alter Table 
```sql
ALTER TABLE Class
ADD email VARCHAR (30);
```