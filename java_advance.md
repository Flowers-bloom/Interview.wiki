# Java进阶
## 线程和进程的区别
- 根本区别：进程是操作系统分配资源的基本单位，而进程是处理器任务调度和执行的基本单位
- 资源开销：进程有独立的代码和数据空间，切换需要较大的开销；而线程共享代码和数据空间，切换代价小
- 包含关系：一个进程可能包含多个线程来执行，所以，可以说，线程是进程的一部分
- 执行过程：一个进程有独立的程序入口、顺序执行序列、程序出口，而线程必须依存在应用程序中  

由于线程共享地址空间，所以没有通信的必要，但要做好同步、互斥，保护共享的全局变量。  

### 进程和进程之间的通信方式
1、管道（pipeline）  
管道是一种半双工的通信方式，**数据只能单向流动**，而且**只能在具有亲缘关系的进程间使用**。进程的亲缘关系通常是指父子进程关系。  
2、有名管道  
有名管道也是半双工的通信方式，但它**支持无亲缘关系进程间的通信**。  
3、信号量（semaphore）  
信号量是一个**计数器**，可以用来控制多个进程对共享资源的访问。它**常作为一种锁机制**，防止某进程正在访问共享资源时，其他进程也访问该资源。因此，主要作为进程间以及同一进程内不同线程之间的同步手段。  
4、消息队列  
消息队列是由消息的链表，存放在内核中并由消息队列标识符标识。消息队列**克服了信号传递信息少、管道只能承载无格式字节流以及缓冲区大小受限等缺点**。  
5、信号  
信号是一种比较复杂的通信方式，用于通知接收进程某个事件已经发生。  
6、共享内存  
共享内存就是映射一段能被其他进程所访问的内存，这段共享内存由一个进程创建，但多个进程都可以访问。共享内存是最快的 IPC 方式，它是针对其他进程间通信方式运行效率低而专门设计的。它往往与其他通信机制，如信号量，配合使用，来实现进程间的同步和通信。  
7、套接字  
套接口也是一种进程间通信机制，与其他通信机制不同的是，它**可用于不同设备及其间的进程通信**。  


## 线程同步与互斥
### 同步
两个或两个以上进程或线程在运行过程中协同步调，按预定的先后顺序运行。比如线程A的运行要依赖线程B产生的数据
### 互斥
就是一个资源同一时刻只能被一个进程或线程占用

## 四大引用类型
强引用 > 软引用 > 弱引用 > 虚引用 （引用级别）
### 强引用
默认使用new的对象为强引用。即使内存空间不够，也不会回收该对象
### 软引用
用来描述一些非必须，但仍有用的对象。内存足够时，软引用对象不会被回收，只有在内存不足时，系统会回收软引用对象，通常用于实现缓存。
### 弱引用
随时可能被垃圾回收器回收，无论内存是否足够，只要JVM开始进行垃圾回收，那些被弱引用关联的对象都会被回收。
### 虚引用
虚引用是所有引用类最脆弱的一个，如果一个对象持有虚引用，那么这个对象随时可能被回收，甚至不能通过get方法来获得其指向的对象。虚引用唯一的作用是，当其指向的对象被回收后，自己被加入到引用队列，用做记录该引用指向的对象已被销毁。

## 缓存算法
- FIFO（first in first out）：先进先出，比如操作系统中的作业调度
- LRU（least recently used）：最近最少使用淘汰算法，基于访问时间，比如Redis的回收策略
- LFU（least frequently used）：最近最少使用淘汰算法，基于访问次数

## IO通信
### BIO
- 特点  
一个线程负责连接、一请求一连接
- 不足  
缺乏弹性伸缩能力，即高并发的情况下会发生线程堆栈溢出，创建新线程失败
- 通信模型   

![BIO](https://s1.ax1x.com/2020/06/17/NZ9aZt.md.png)

### 伪异步IO
- 特点  
将连接投入线程池，通过线程池的消息队列的大小和最大线程数可保证资源占用可控
- 不足  
在高并发情况下，会发生线程池阻塞情况
- 通信模型  

![伪异步IO](https://s1.ax1x.com/2020/06/17/NZ9css.md.png)

### NIO
- 特点
    - 缓冲区Buffer  
    数据的读写用缓冲区处理，即任何的数据访问都是通过缓冲区的
    - 通道Channel  
    与流的不同之处：流分输入流和输出流，是单向的；而通道是双向的，同一时刻可以出现输入和输出
    - 多路复用器Selector   
    当某个channel发生读或者写时，就会被selector轮询出来，然后获取就绪selection的集合，进行IO操作。由于JDK使用epoll代替传统的selector实现，epoll没有最大并发连接数限制

## 多线程
优点：
- 发挥多核CPU优势
- 防止单核情况下的阻塞
- 便于建立模型，解决实际问题

### 1、创建线程
- 继承Thread类
- **实现Runable接口**

比较而言，第二种方式更好，因为实现接口的方式比继承类的方式更灵活，也能减少程序之间的耦合度。

### 2、Runnable接口和Callable接口的区别
Runable接口的run方法的返回值是void，而Callable接口的call方法的返回值是泛型，和Future、FutureTask配合可以获取线程返回结果  
多线程相对于单线程主要的复杂之处在于，多线程具有未知性，不易判断某条线程是否执行。而Callable接口可以获取多线程结果，用处是很大的 

### 3、线程状态

- 新状态  
线程对象已创建，还未调用start方法。  
- 可运行状态  
当线程有资格运行，但调度程序还没有把它选为运行线程时的状态。此时可能处于等待、阻塞、睡眠状态。
- 运行状态  
被调度程序选为运行线程时的状态。
- 死亡态  
当一个线程执行完run方法后，就可以认为处于死亡态。虽然此时线程对象还存活，但已经不是可执行的了。

![线程状态转换图](https://gitee.com/chenssy/blog-home/raw/master/image/series-images/interview/201911071001_2.png)

### 4、常用线程状态转换方法
- sleep  
线程休眠
- wait  
线程等待
- yield  
线程让步，暂停当前线程，执行其他优先级相等的线程
- join  
将交替执行的线程合并为顺序执行的线程来执行
- notify  
唤醒对象中的一个处于等待的线程，究竟唤醒哪个等待的线程由JVM决定，且与线程优先级无关
- notifyAll  
唤醒对象中的所有等待线程

### 5、如何在两个线程间共享数据
通过在线程之间共享对象就可以了，然后通过wait/notify/notifyAll、await/signal/signalAll进行唤起和等待，比方说阻塞队列BlockingQueue就是为线程之间共享数据而设计的

### 6、sleep和wait的区别，wait和notify（notifyAll）释放锁时的区别
两者都是阻塞当前线程的方法，sleep方法是线程类Thread的静态方法，它阻塞时**对象的锁依然保持**；wait是Object类的方法，调用时**当前线程会立即释放对象的锁**。

wait是立即释放对象锁，而notify（notifyAll）则需要等待线程剩余代码执行完才会释放锁。

### 7、判断对资源的访问是否线程安全
如果一个资源的创建、使用和销毁都在一个线程内完成，不会脱离该线程的控制，那么该资源就是线程安全的。

### 8、锁
Java每个对象都有且仅有一个内置锁，如果有一个线程获得该锁，那么没有其他的线程可以获得该锁，直到第一个线程释放该锁。

锁和同步（synchronized）要点：  
- 同步可对方法或代码块，而不能修饰变量和类
- 同步代码块或方法时，会对该对象加锁，那么其他线程将无法访问该对象synchronized修饰的方法，因为一个对象只有一把锁
- 同步类静态方法时，是对class对象进行加锁，所以，两个线程分别调用该类synchronized修饰的静态方法和实例方法时，是可行的，因为两个方法加的锁不是同一把
- 为了提高运行效率，尽量使用同步代码块的方式

### 9、线程池的功能
避免频繁地创建和销毁线程，达到**线程对象的复用**。另外，使用线程池还可以根据项目**灵活地控制并发的数目**。

### 10、synchronized和ReentrantLock的区别
synchronized是修饰符，而ReentrantLock是类，这是最大的区别。因为ReetrantLock是类，所以比synchronized具有更高的可扩展性。
- ReentrantLock可以对获取锁的等待时间进行设置，这样就避免了死锁
- ReentrantLock可以获取各种锁的信息
- ReentrantLock可以灵活地实现多路通知

### 11、ReadWriteLock相比于ReentrantLock的优势
由于ReentrantLock在两个线程读同一个数据时也会加锁，降低了性能。所以，出现了ReadWriteLock（读写锁），ReadWriteLock是一个接口。ReentrantReadWriteLock是ReadWriteLock接口的一个具体实现，实现了读写分离，提高了读写性能。

### 12、如何唤醒阻塞线程
如果线程是因为调用了wait()、sleep()或者join()方法而导致的阻塞，可以中断线程，并且通过抛出InterruptedException来唤醒它；如果线程遇到了IO阻塞，无能为力，因为IO是操作系统实现的，Java代码并没有办法直接接触到操作系统。

### 13、Java中用到的线程调度算法，以及Thread.sleep(0)的作用
线程调度算法是抢占式的。所以，为了优先级低的线程也能获得CPU控制权，从而有了Thread.sleep(0)，其功能就是手动触发一次操作系统分配时间片的操作。

### 14、CAS
CAS，全称为Compare and Swap，即比较-替换，也称之为无锁机制。假设有三个操作数：内存值V、旧的预期值A、要修改的值B，当且仅当预期值A和内存值V相同时，才会将内存值修改为B并返回true，否则什么都不做并返回false。当然CAS一定要volatile变量配合，这样才能保证每次拿到的变量是主内存中最新的那个值，否则旧的预期值A对某条线程来说，永远是一个不会变的值A，只要某次CAS操作失败，永远都不可能成功。

#### ABA问题
如果一个变量V的初次读取值为A，在准备赋值时检查到它的值还是A，此时，不能说明A的没有发生改变（可能发生的A->B->A的改变）。  
解决办法：引入版本号，每次访问加1（A-B-A就会变成1A-2B-3A）  

```java
// CAS原理简单实现
public class CASTEST{ 

    public static void main(String[] args) {
        CAS cas = new CAS();

        for (int i=0; i<10; i++) {
            new Thread(() -> {
                int expectValue = cas.getValue();
                int newValue = 100;
                
                boolean flag = cas.compareAndSet(expectValue, newValue);
                System.out.println(flag);
            });
        }
    }
}

class CAS {
    private volatile int value;

    public int getValue() {
        return value;
    }

    private synchronized int compareAndSwap(int expectValue, int newValue) {
        int oldValue = this.value;

        if (oldValue == expectValue) {
            this.value = newValue;
        }

        return oldValue;
    }

    public boolean compareAndSet(int expectValue, int newValue) {
        return expectValue == compareAndSwap(expectValue, newValue);
    }
}
```

### 15、乐观锁和悲观锁
- 乐观锁：就像它的名字一样，对于并发间操作产生的线程安全问题持乐观状态，乐观锁认为竞争不总是会发生，因此它不需要持有锁，将CAS比较-替换这两个动作作为一个原子操作尝试去修改内存中的变量，如果失败则表示发生冲突，那么就应该有相应的重试逻辑。

- 悲观锁：还是像它的名字一样，对于并发间操作产生的线程安全问题持悲观状态，悲观锁认为竞争总是会发生，因此每次对某资源进行操作时，都会持有一个独占的锁，就像synchronized，不管三七二十一，直接上了锁就操作资源了。

### 16、可重入锁
可重入锁，简而言之，就是已经持有该对象的锁，可以再次执行需要申请锁的代码。
synchronized和ReetrantLock都是可重入锁。可重入锁关联一个线程持有者和一个计数器，计数器为0时，表示该锁没有被持有，拿到锁的线程进入时，计数器递增，退出时，计数器递减

### 17、生产者消费者模型
#### 作用
- 最重要的作用是**平衡生产者的生产能力和消费者的消费能力，从而提高整个系统的运行效率**
- 另一个附带功能是**解耦**，减少生产者和消费者之间的联系和制约

```java
/**
 * @Author neuq-xjh
 * @Date 2020/6/23 0023
 * @Description
 */
public class Procedure {

    public static void main(String[] args) {
        Procedure procedure = new Procedure();

        new Thread(() ->  {

            for (int i=0; i<100; i++) {
                new Thread(procedure.new Producer()).start();

                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }).start();

        try {
            Thread.sleep(5000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        new Thread(() ->  {

            for (int i=0; i<100; i++) {
                new Thread(procedure.new Consumer()).start();

                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }).start();

//        new Thread(procedure.new Producer()).start();
//        new Thread(procedure.new Consumer()).start();
//
//        new Thread(procedure.new Producer()).start();
//        new Thread(procedure.new Consumer()).start();
//
//        new Thread(procedure.new Producer()).start();
//        new Thread(procedure.new Consumer()).start();
    }

    private static int COUNT = 0;
    private static int BUFFER_SIZE = 10;
    private static String LOCK = "lock";

    class Producer implements Runnable {
        @Override
        public void run() {
            synchronized (LOCK) {
                while (COUNT == BUFFER_SIZE) {
                    try {
                        LOCK.wait();
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }

                COUNT++;
                System.out.println("生产者生产，数量：" + COUNT);
                LOCK.notifyAll();
            }
        }
    }

    class Consumer implements Runnable {
        @Override
        public void run() {
            synchronized (LOCK) {
                while (COUNT == 0) {
                    try {
                        LOCK.wait();
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }

                COUNT--;
                System.out.println("消费者消费， 数量：" + COUNT);
                LOCK.notifyAll();
            }
        }
    }
}

```

其他方法：
- 使用阻塞队列BlockingQueue

## LRU缓存
LRU是Least Recently Used 的缩写，翻译过来就是“最近最少使用”，LRU缓存就是使用这种原理实现，简单的说就是缓存一定量的数据，当超过设定的阈值时就把一些过期的数据删除掉。  
Java里面实现LRU缓存通常有两种选择，一种是使用LinkedHashMap，一种是自己设计数据结构，使用链表+HashMap。
### LinkedHashMap实现
其中，也有两种方法，一种是继承（extends），一种是委托（delegation）。委托要比继承优雅些。
```java
import java.util.*;

class LRUCache<K,V> extends LinkedHashMap<K, V> {
    private final int MAX_CACHE_SIZE;

    public LRUCache(int cacheSize) {
        // 根据cacheSize和加载因子计算Map容量，+1确保当达到cacheSize时不会触发Map的扩容
        super((int) Math.ceil(cacheSize / 0.75) + 1, 0.75f, true);
        MAX_CACHE_SIZE = cacheSize;
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry eldEntry) {
        return size() > MAX_CACHE_SIZE;
    }
}
```

```java
import java.util.*;

class LRUCache<K,V> {
    private final int MAX_CACHE_SIZE;
    private final float DEFLAUT_LOAD_FACTOR = 0.75f;
    LinkedHashMap<K,V> map;

    public LRUCache(int cacheSize) {
        MAX_CACHE_SIZE = cacheSize;
        // 根据cacheSize和加载因子计算Map容量，+1确保当达到cacheSize时不会触发Map的扩容
        map = new LinkedHashMap<K,V>((int)Math.ceil(cacheSize / DEFLAUT_LOAD_FACTOR)+1, DEFLAUT_LOAD_FACTOR, true) {
                @Override
                protected boolean removeEldestEntry(Map.Entry eldEntry) {
                    return size() > MAX_CACHE_SIZE;
                }
            };
    }
    
    // 需要手动将各种操作方法同步
    public synchronized void put(K key, V value) {
        map.put(key, value);
    }

    public synchronized V get(K key) {
        return map.get(key);
    }

    public synchronized void remove(K key) {
        map.remove(key);
    }

    public synchronized Set<Map.Entry<K, V>> getAll() {
        return map.entrySet();
    }

    public synchronized int size() {
        return map.size();
    }

    public synchronized void clear() {
        map.clear();
    }
}
```

### CountDownLatch
CountDownLatch是一个同步工具类，它允许一个或多个线程一直等待，直到其他线程执行完后再执行。  
原理：CountDownLatch是通过一个计数器来实现的，计数器的初始化值为线程的数量。每当一个线程完成了自己的任务后，计数器的值就相应得减1。当计数器到达0时，表示所有的线程都已完成任务，然后在闭锁上等待的线程就可以恢复执行任务。

### AQS
全称AbstractQueuedSynchronizer，即抽象的队列同步器。AQS定义了一套多线程访问共享资源的同步器框架，许多同步类实现都依赖于它，如常用的ReentrantLock/Semaphore/CountDownLatch等。  
