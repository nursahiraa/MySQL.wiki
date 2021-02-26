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
```
DROP TABLE table_name;
```