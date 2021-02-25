## How to start MySQL

```sql
% mysql
zsh: command not found: mysql
% alias mysql=/usr/local/mysql/bin/mysql
% mysql
ERROR 1045 (28000): Access denied for user 'user1'@'localhost' (using password: NO)

% mysql --user=root -p
Enter password: 

Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 14
Server version: 8.0.23 MySQL Community Server - GPL

Copyright (c) 2000, 2021, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> select * from IntecDB.Member;
+----------+-----------------+------------------+--------------+
| MemberID | MemberGivenName | MemberFamilyName | BandName     |
+----------+-----------------+------------------+--------------+
| 0001     | Dylan           | Stoddart         | ComputerKidz |
| 0005     | Xiangfei        | Jha              | ComputerKidz |
| 0009     | Mahesh          | Ravuru           | ITWizz       |
| 0025     | Vandana         | Graham           | ITWizz       |
+----------+-----------------+------------------+--------------+
4 rows in set (0.00 sec)

mysql> 

```