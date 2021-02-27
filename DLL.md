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

## Alter Table 
```sql
ALTER TABLE Class
ADD email VARCHAR (30);
```