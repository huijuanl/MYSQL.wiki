索引优化
--

* 经常出现在关键字where、order by、group by、distinct后面的字段，建立索引。 
 
 > 对查询进行优化，应该尽量避免全表扫描，因此可以在where及group by、distinct、order by 的列上建立索引

* 对于离散度不大的列没有必要创建索引。

* 离散度大的列放在联合索引的前面

  判断离散程度的方法是： 

```
select count(distinct ziduan1),count(distinct ziduan2) from tablename
```
不使用某些关键字避免全表扫描
--



参考链接
--
https://www.zhihu.com/question/36431635