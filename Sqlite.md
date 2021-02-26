## Get table structure in command line

```sql
SELECT sql 
FROM sqlite_master 
WHERE tbl_name = 'Customers';
```

## References:
1. https://database.guide/4-ways-to-get-information-about-a-tables-structure-in-sqlite/