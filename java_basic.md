# Java基础
## 数据类型
### Integer和int的区别 
- Integer为封装类，而int是基本数据类型，两者通过装箱和拆箱实现自动转换。装箱和拆箱实际上调用的是Integer的intValue方法和valueOf方法。    
- Integer和int不可以通过`=`进行比较，而是使用Integer.intValue()方法和int值进行比较。
- Integer在-128~127范围内的对象相等，因为Integer类内部缓存了该范围内的对象实例。

### String、StringBuilder和StringBuffer的区别
- String和StringBuilder、StringBuffer都是通过一个char数组存储字符串的，不同的是String由final修饰，而StringBuilder和StringBuffer是可变的char数组。
- StringBuilder在多线程情况下是不安全的，而StringBuffer是线程安全的。（StringBuilder不是线程安全的的原因是，在StringBuilder的实现源码中使用了非原子操作）

## HashMap和HashTable的区别
- 继承父类不同  
HashMap继承AbstractMap类，提供快速迭代器Iterator，而HashTable继承Dictionary类，提供枚举器。

- 空值支持不同  
HashMap支持空键和空值，而HashTable不支持。

- 线程安全性不同  
HashMap不是线程安全的，而HashTable是线程安全的；  
HashMap在多线程情况下，容易发生死锁，但在单线程操作中效率高，如果要用于多线程操作，则使用同样是线程安全的ConcurrentHashMap（分段锁），且它的效率要比HashTable高很多。

- 扩容方式不同  
HashMap每次扩容到2的幂次方大小，取模时使用位运算；
HashTable每次扩容的是素数、奇数，使得哈希结果更均匀，减少哈希冲突。

### Java函数参数传递方式
- 值传递  
基础数据类型，eg：int、float、char、boolean等。

- 引用传递   
引用数据类型，eg：数组、字符串（本质是字符数组）、List、类等

### volatile、synchronized和AtomicInteger
- volatile  
简单变量修饰符，**原理在于将主内存区域中的变量值瞬时同步到每个线程的变量存储区域，实现线程同步**，一定程度上保证变量操作是原子级别的。  
PS：如果变量的值由自身的上一个值决定时（如：n++，n=n+1），该操作将不会是原子级别，此时如果要保证原子性，需要使用synchronized修饰。

- synchronized  
代码块或方法修饰符，保证一段代码或方法同步执行。原理在于**通过加对象锁或类锁实现代码或方法的同步执行**。

- AtomicInteger  
线程安全的全局计数器。相比于synchronized使用对象锁实现线程安全，AtomicInteger使用**CAS乐观锁机制**实现线程安全，占用资源更少且高效。

