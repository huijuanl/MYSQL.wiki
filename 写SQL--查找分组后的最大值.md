问题可参考https://segmentfault.com/q/1010000004138670
```
mysql> select * from test;
+----+-------+-----+-------+
| id | name  | age | class |
+----+-------+-----+-------+
|  1 | wang  |  11 |     3 |
|  2 | qiu   |  22 |     1 |
|  3 | liu   |  42 |     1 |
|  4 | qian  |  20 |     2 |
|  5 | zheng |  20 |     2 |
|  6 | li    |  33 |     3 |
+----+-------+-----+-------+
```
问题：如何选出每班年龄最大者？要求返回符合要求的一行

尝试一： 
  ```
  selecet id,name,Max(age),class group by class
  ```   
  上面这个写法是错误的，因为
   **包含group by 的SQL语句，select的列要么是聚合函数，要么只能出现在group by 子句中**

参考链接
--
https://segmentfault.com/q/1010000004138670
https://segmentfault.com/a/1190000004157112