# Java进阶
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

### 15、乐观锁和悲观锁
- 乐观锁：就像它的名字一样，对于并发间操作产生的线程安全问题持乐观状态，乐观锁认为竞争不总是会发生，因此它不需要持有锁，将CAS比较-替换这两个动作作为一个原子操作尝试去修改内存中的变量，如果失败则表示发生冲突，那么就应该有相应的重试逻辑。

- 悲观锁：还是像它的名字一样，对于并发间操作产生的线程安全问题持悲观状态，悲观锁认为竞争总是会发生，因此每次对某资源进行操作时，都会持有一个独占的锁，就像synchronized，不管三七二十一，直接上了锁就操作资源了。

### 16、生产者消费者模型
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