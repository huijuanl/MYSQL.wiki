索引优化
--

* 经常出现在关键字where、order by、group by、distinct后面的字段，建立索引。 
 
 > 对查询进行优化，应该尽量避免全表扫描，因此可以在where及group by、distinct、order by 的列上建立索引

* 对于离散度不大的列没有必要创建索引。

* 离散度大的列放在联合索引的前面

  判断离散程度的方法是： 

```
select count(distinct ziduan1),count(distinct ziduan2) from tablename//count越大越离散
```

* 索引一般情况下都是高效的。不过凡是都有两面性，索引是以空间换时间的一种策略，索引本身在提高查询效率的同时会影响插入、更新、删除的效率。不当的使用索引不仅增加了写操作的负担，也会影响读取的效率。索引越多，数据库分析的越慢。 

注意点：

（1）InnoDB 每个索引都会加上主键，联合索引不要加上主键，innodb会自动加，否则会冗余。 

（2）索引存在的目的是为了加快查询的效率，不过不是索引越多越好，建立索引要适当才好。过多的索引会增加数据库判断使用什么索引来查询的开
销，所以，有时候也会出现以去掉重复或者无效的索引为优化手段的优化方式。

（3）主键已经是索引了，所以primay key 的主键不用再设置unique唯一索引了。

不使用某些关键字避免全表扫描
--
* 少用like。下面的查询也将导致全表扫描： 
```
select id from t where name like '%abc%'
```

* 少用null 

应尽量避免在 where 子句中对字段进行 null 值判断，否则将导致引擎放弃使用索引而进行全表扫描，如：
```
select id from t where num is null
```
可以在num上设置默认值0，确保表中num列没有null值，然后这样查询：
```
select id from t where num=0
```
* in 和 not in 也要慎用，否则会导致全表扫描，如：
```
select id from t where num in(1，2，3)
```
对于连续的数值，能用 between 就不要用 in 了：
```
select id from t where num between 1 and 3
```

* 应尽量避免在 where 子句中使用!=或<>操作符，否则引擎将放弃使用索引而进行全表扫描。

解决方法：通过把不等于操作符改成or，可以使用索引，避免全表扫描。例如，
把column<>’aaa’，改成column<’aaa’ or column>’aaa’，就可以使用索引了。

尽量避免使用子查询
--
带有子查询的sql，执行奇慢无比。


尽量选择数据量少的表作为主表
--
多表join时尽量用小表去join大表，比如left join的时候，主表的所有列都会保留，如果主表的数据量少占用的内存更小。

参考链接
--
https://www.zhihu.com/question/36431635
https://github.com/jxnu-liguobin/Java-Learning-Summary/blob/master/src/cn/edu/jxnu/questions/MySQL.md