# Lucene
## 简介
类似于数据库一样的全文检索工具。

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

## 检索过程
- 对查询语句进行词法分析，得到一系列词（Term）
- 对查询结果进行语法分析，得到一个查询树
- 将索引读入内存，利用查询搜索索引，得到每个词（Term）的文档链表
- 对文档链表进行集合操作后，得到结果文档
- 将结果文档按查询相关性进行排序
- 返回查询结果文档

## 两种索引
- 倒排索引用于全文检索，和范围查询
- 正排索引用于排序和聚合（即分组）操作