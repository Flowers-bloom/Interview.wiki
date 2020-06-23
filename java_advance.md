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