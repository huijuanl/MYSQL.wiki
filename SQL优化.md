对select优化
--

* 经常出现在关键字where、order by、group by、distinct后面的字段，建立索引。 
 
 > 对查询进行优化，应该尽量避免全表扫描，因此可以在where及group by、distinct、order by 的列上建立索引