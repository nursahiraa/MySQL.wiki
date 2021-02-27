<img width="800" alt="Screenshot 2021-02-27 at 8 27 29 PM" src="https://user-images.githubusercontent.com/77906502/109387123-68e78700-793a-11eb-884f-f8da6829cded.png">





## From inner 
```sql
SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```

## From Left 
```sql
SELECT Orders.OrderID, Orders.CustomerID, Customers.CustomerName, Orders.OrderDate
FROM Orders
LEFT JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```

## From Right 
```sql

SELECT Orders.OrderID, Customers.CustomerID, Customers.CustomerName, Customers.ContactName, Customers.Country, Orders.OrderDate
FROM Orders
RIGHT JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```
## Full Outer Join 
```sql
SELECT Orders.OrderID, Customers.CustomerID, Customers.CustomerName, Customers.ContactName, Customers.Country, Orders.OrderDate
FROM Orders
LEFT JOIN Customers ON Orders.CustomerID=Customers.CustomerID
UNION
SELECT Orders.OrderID, Customers.CustomerID, Customers.CustomerName, Customers.ContactName, Customers.Country, Orders.OrderDate
FROM Orders
RIGHT JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```
