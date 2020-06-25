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
### 线程状态

- 新状态  
线程对象已创建，还未调用start方法。  
- 可运行状态  
当线程有资格运行，但调度程序还没有把它选为运行线程时的状态。此时可能处于等待、阻塞、睡眠状态。
- 运行状态  
被调度程序选为运行线程时的状态。
- 死亡态  
当一个线程执行完run方法后，就可以认为处于死亡态。虽然此时线程对象还存活，但已经不是可执行的了。

![线程状态转换图](https://gitee.com/chenssy/blog-home/raw/master/image/series-images/interview/201911071001_2.png)

### 常用线程状态转换方法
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

#### sleep和wait的区别
sleep方法是线程类Thread的静态方法，调用此方法会让当前线程暂停执行指定的时间，将执行机会让给其他线程，但是**对象的锁依然保持**，因此休眠时间结束后会自动恢复，线程回到就绪状态。  
wait是Object类的方法，调用对象的wait()方法导致**当前线程放弃对象的锁**（线程暂停执行），进入对象的等待池（wait pool），只有调用对象的notify()方法（或notifyAll()方法）时才能唤醒等待池中的线程进入等锁池（lock pool），如果线程重新获得对象的锁就可以进入就绪状态。

### 判断对资源的访问是否线程安全
如果一个资源的创建、使用和销毁都在一个线程内完成，不会脱离该线程的控制，那么该资源就是线程安全的。

### 锁
Java每个对象都有且仅有一个内置锁，如果有一个线程获得该锁，那么没有其他的线程可以获得该锁，直到第一个线程释放该锁。

锁和同步（synchronized）要点：  
- 同步可对方法或代码块，而不能修饰变量和类
- 同步代码块或方法时，会对该对象加锁，那么其他线程将无法访问该对象synchronized修饰的方法，因为一个对象只有一把锁
- 同步类静态方法时，是对class对象进行加锁，所以，两个线程分别调用该类synchronized修饰的静态方法和实例方法时，是可行的，因为两个方法加的锁不是同一把
- 为了提高运行效率，尽量使用同步代码块的方式

### 线程交互


## 生产者消费者模型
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