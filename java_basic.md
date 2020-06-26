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

## Java函数参数传递方式
Java语言的方法调用只支持参数的值传递。当一个对象实例作为一个参数被传递到方法中时，参数的值就是对该对象的引用。
- 传递对象的值   
基础数据类型，eg：int、float、char、boolean等。

- 传递对象的引用     
引用数据类型，eg：数组、字符串（本质是字符数组）、List、类等

## 重载和重写的区别
两者都是实现多态的方式。  
重载是发生在一个类中，同名方法有不同的参数列表（参数类型或参数个数不同，或者两者都不同），注意重载对方法返回值没有要求；  
重写是发生在子类和父类之间，要求子类重写方法与父类被重写方法有相同的返回类型，且不能比父类声明更多的异常。

## 抽象类和接口的异同
抽象类和接口都不能够实例化，但可以定义抽象类和接口类型的引用。  
一个类如果继承了某个抽象类或者实现了某个接口都需要对其中的抽象方法全部进行实现，否则该类仍然需要被声明为抽象类。  
接口比抽象类更加抽象，因为抽象类中可以定义构造器，可以有抽象方法和具体方法，而接口中不能定义构造器而且其中的方法全部都是抽象方法。  
抽象类中的成员可以是private、默认、protected、public的，而接口中的成员全都是public的。抽象类中可以定义成员变量，而接口中定义的成员变量实际上都是常量。

## Volatile、Synchronized和AtomicInteger
- Volatile  
简单变量修饰符，**原理在于将主内存区域中的变量值瞬时同步到每个线程的变量存储区域，实现线程同步**，一定程度上保证变量操作是原子级别的。  
PS：如果变量的值由自身的上一个值决定时（如：n++，n=n+1），该操作将不会是原子级别，此时如果要保证原子性，需要使用synchronized修饰。

- Synchronized  
代码块或方法修饰符，保证一段代码或方法同步执行。原理在于**通过加对象锁或类锁实现代码或方法的同步执行**。

- AtomicInteger  
线程安全的全局计数器。相比于synchronized使用对象锁实现线程安全，AtomicInteger使用**CAS乐观锁机制**实现线程安全，占用资源更少且高效。

## final
- 修饰类   
表示类不能被继承
- 修饰方法  
表示方法不能被子类重写
- 修饰变量  
    - 基本类型变量  
    值一旦被初始化，不能被修改
    - 引用类型变量  
    初始化之后。不能被指向另外一个对象 