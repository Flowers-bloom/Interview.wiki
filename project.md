# 项目
## 近享
### 难点
- 商品检索、商品检索提示和热门搜索  
采用[Lucene](https://github.com/Flowers-bloom/Interview/wiki/Lucene)全文检索技术。

> 在数据可见性上，与数据库不同的是，IndexReader对于索引的读取是以类似快照的方式。于是，如果在IndexReader读取索引之后，IndexWriter有新的数据commit，那对于IndexReader也是不可见的。只有重新打开IndexReader，那么才可以访问到新提交的数据。

    - 对比着关系数据库，理解Lucene的核心概念，如：文档（Document）、域（Field）、词（Term）
    - 需要正确理解Lucene各种数据结构，才可以确定各种数据的保存方式
    - Lucene近实时搜索
        - 搜索端持有IndexWriter  
        可看到最新数据以及未提交的数据，但IndexReader打开索引后，持有的IndexWriter新写入的未提交数据不可见。该方式不适用集群或分布式项目，单点项目可以使用。
        - 搜索端不持有IndexWriter
        使用SearcherManager管理IndexReader的关闭和重建，从而实现近实时搜索。
    - 复杂组合查询
    使用BooleanQuery，并加入交、并集合运算，及排序实现复杂查询
    - 商品检索提示及热门搜索
    商品检索提示，就是简单搜索词，并返回相似度最高的几个；热门搜索，就是将索引按搜索频率逆序排序，返回搜索频率最高的几个。        
- 买卖家聊天
采用[Netty](https://github.com/Flowers-bloom/Interview/wiki/Netty)技术实现
    - 自定义编写传输协议、序列化方式、编码器、解码器、以及handler类