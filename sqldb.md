# 关系数据库
## 数据类型
- char、varchar、text
char是定长类型，varchar、text是变长类型。char适合保存较短且长度接近的字符串，而varchar、text适合保存不定长且长度较长的字符串。char比varchar速度快，在同样长度下，varchar比text速度快。varchar设置合适的长度，有利于节省内存。  
PS：varchar（10）对于英文和中文的限制都是10个。

- decimal
该字段用于存储精度要求比较高的数据。

- tinyint
常把tinyint（1）作为boolean类型使用。

- null
null值同样占用空间。

## 索引
- 类型  
常见为B+Tree、Hash

- 建立策略
    - 常在where、between后面的字段、表连接字段、group by和order by后面的字段等上面建立索引
    - 当where f1 and f2这种多条件的查询频繁使用且有响应速度要求时，可考虑建立联合索引（注意最左优先原则：将使用最频繁的列放在最左边）
    - 是否有必要建立索引，很大程度上取决于索引选择性：`索引的选择性 =  不重复的索引值 /  记录总数`
    - 避免在值为null的列上建立索引，因为null也会占用磁盘空间，从而降低索引效率

