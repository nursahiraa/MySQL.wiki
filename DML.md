## Input Data 
```sql
INSERT INTO Class (ClassID, Description, StartDate, ClassTime, NoOfSessions, AdultsOnly)
VALUES ('DAY01', 'Yoga beginners', '2016-01-12', '11:00', '5', 'TRUE');

```

## Show The Result 
```sql
select * from class;
```

## Shows Certain Results 
```sql
SELECT MemberID, MemberGivenName FROM IntecDB.Member
where MemberID = "0009";
```

## Add New Data
```sql
update Class set email='abc@gmail.com'WHERE ClassID='DAY01';
```

## Make a Data Become Null 
```sql
update Class set email=null WHERE ClassID='DAY01';
```

## Delete Data 
```sql
DELETE FROM Class WHERE ClassID='DAY16';
```


