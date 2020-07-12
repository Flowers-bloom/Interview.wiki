# Lucene
## 简介
类似于数据库一样的全文检索工具。有文档（Document）、域（Field）、词（Term）等核心概念。支持模糊、精确、匹配、范围、多条件等多种查询方式。

## 概念理解
倒排索引，由Term index、Term Dictionary、Posting List组成  

正排索引：DocId -> Fields的正向对应关系（类似于关系数据库的 id -> name, sex, age）  
倒排索引：Field -> Posting List（符合某个Term的DocId）（男 -> [1,3,4]）

1）单个Field的值称为Term，[1,3,4]称为Posting List。  
2）一个Field下会有很多值，如果没有经过处理进行搜索很慢，而**排序之后，使用二分查找**，效率高很多。所以，一个Field下的值经过排序后的序列就是Term Dictionary。  
3）有了Term Dictionary可以减少比较次数和读磁盘次数。但磁盘的随机读操作太昂贵，所以，还是有必要把一些数据缓存到内存中。但整个Term Dictionary太大，无法完整放到内存，所以有了Term Index，就像是字典的章节目录一样，其**本质是Trie Tree**。    


## 数据类型
|  名称 |  说明 |
| :------------: | :------------: |
| IntPoint | 对int型字段索引，只索引不存储 |
| FloatPoint | 对float型字段索引，其它同上 |
| LongPoint | 对long型字段索引，其它同上 | 
| DoublePoint | 对double型字段索引，其它同上 |
| BinaryDocValuesField | 存储byte类型，只索引不存储 |
| NumericDocValuesField | 存储long型字段，用于评分、排序和值检索，如果需要存储值，还需要添加一个单独的StoredField实例 | 
| SortedDocValuesField | 为数字或字符串值建立索引，可排序，如果需要存储值，还需要添加一个单独的StoredField实例 |
| StringField | 只索引但不分词，是否存储可选，所有的字符串会作为一个整体进行索引，例如通常用于id等 |
| TextField | 索引并分词，是否存储可选，常用于搜索字段 |
| StoredField | 只存储Field的值 |


## 查询方式
|  查询方式 |  说明 |
| :------------: | :------------: |
| TermQuery | 精确查询  |
| TermRangeQuery | 查询一个范围 | 
| PrefixQuery | 前缀匹配查询  |
| WildcardQuery | 通配符查询  |
| BooleanQuery | 多条件查询  |
| PhraseQuery | 短语查询  |
| FuzzyQuery | 模糊查询  |
| Queryparser| 万能查询（上面的都可以用这个来查询到） |  


## 检索过程
- 对查询语句进行词法分析，得到一系列词（Term）
- 对查询结果进行语法分析，得到一个查询树
- 将索引读入内存，利用查询搜索索引，得到每个词（Term）的文档链表
- 对文档链表进行集合操作后，得到结果文档
- 将结果文档按查询相关性进行排序
- 返回查询结果文档

## 两种索引
> 反向索引就是生活中经常见到的普通索引，正向索引在工作中没有任何意义。反向索引之所以在搜索引擎中中被冠以新词，是因为在它之前要先创建正向索引。  
1  --->  I love you  
2  --->  I love you too  
4  --->  I dislike you  
如果用单词作为索引，而句子位置作为被索引元素，则索引发生倒置:  
I : {1,2,3}  
love : {1,2}  
you : {1,2,3}  
dislike : {3}  
如果要检索I dislike you这句话，那么就可以这么计算 : {1,2,3} ^ {3} ^ {1,2,3} (^是交集)  


- 倒排索引用于全文检索，和范围查询
- 正排索引用于排序和聚合（即分组）操作

## Lucene与Mysql比较
1）Lucene的Term Index和Term Dictionary对应的就是Mysql的B+Tree功能，为key提供索引。  
2）Term Index**在内存中以FST形式保存**，占用内存小，查询速度非常快；而Mysql的B+Tree需要**读磁盘**比较，速度慢很多。  
3）Lucene的**不同数据类型采用不同的索引方式**，Mysql只有B+Tree索引和哈希索引方式  
4）Lucene可以**使用逻辑操作（AND、OR等）组合使用索引进行检索**，而Mysql必须根据查询场景建立联合索引，且要遵从最左原则。  
5）Term Dictionary在磁盘上分block存储，一个block使用公共前缀压缩，比如以AB开头的单词把AB省去，相对于B+Tree节省磁盘空间。  

## Lucene的FST存储结构
优点：  
- 空间占用小。通过对词典中单词前缀和后缀的重复利用，压缩了存储空间  
- 查询速度快。O(len(str))的查询时间复杂度。  

构造过程：  
[FST构造过程](https://developer.aliyun.com/article/21)

FST本质就是一个有向无环图，重复利用了前后缀。

## 中文分词器的数据结构
AC自动机是一种常用的**多模式匹配算法**，基于**字典树(trie树)的数据结构**和**KMP算法的失败指针的思想**来实现，有不错的性能并且实现起来非常简单。