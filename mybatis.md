# Mybatis
## 查询原理
以mapper的class类型为键，mapper的代理工厂为值，构成了一个Map，并注入到Mapper容器中。

使用@Autowired自动装配接口bean，实际上是从MapperRegistry中取出mapper的代理工厂，生成mapper代理类，并使用**JDK动态代理技术**实现对应接口中定义的方法，最后将定义的sql委托给SQLSession进行查询。