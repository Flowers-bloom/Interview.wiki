# Netty
## 线程模型
[Netty线程模型](https://www.infoq.cn/article/netty-threading-model)

### 服务端
服务端监听线程和 IO 线程分离，原理如下：  
![服务端线程原理](https://static001.infoq.cn/resource/image/e5/63/e5da0c60482a1b0f48374ad571822a63.png)

服务端有2个EventLoopGroup，其中**bossGroup线程组实际上就是Acceptor线程池**，用来处理客户端的 TCP 连接请求，**如果系统只有一个服务端端口需要监听，则建议 bossGroup 线程组线程数设置为 1**。

另1个 EventLoopGroup 实际就是一个 EventLoop 线程组，负责管理 EventLoop 的申请和释放。

**workerGroup 是真正负责 I/O 读写操作的线程组**，通过 ServerBootstrap 的 group 方法进行设置，用于后续的 Channel 绑定。

### 客户端
工作原理图如下：  
![客户端线程原理](https://static001.infoq.cn/resource/image/6c/64/6c0700d85a33d2bd5d6528b764c1e464.png)

客户端只需要创建一个EventLoopGroup来建立socketChannel连接。

### NioEventLoop 
NioEventLoop 是 Netty 的 Reactor 线程，它的职责如下：

- 作为服务端 Acceptor 线程，负责处理客户端的请求接入；
- 作为客户端 Connecor 线程，负责注册监听连接操作位，用于判断异步连接结果；
- 作为 IO 线程，监听网络读操作位，负责从 SocketChannel 中读取报文；
- 作为 IO 线程，负责向 SocketChannel 写入报文发送给对方，如果发生写半包，会自动注册监听写事件，用于后续继续发送半包数据，直到数据全部发送完成；
- 作为定时任务线程，可以执行定时任务，例如链路空闲检测和发送心跳消息等；
- 作为线程执行器可以执行普通的任务线程（Runnable）。

## 高性能原因
- 异步非阻塞IO  
采用基于事件驱动的IO多路复用技术，可以应对大量并发请求
- 高性能的Reactor线程模型  
服务端采用**主从Reactor线程模型**，主线程负责客户端TCP连接，从线程负责客户端IO读写操作。并且，Client连接有很多，但是NIO 线程数是比较少的。**一个NIO 线程可以同时绑定到多个Client（IO多路复用技术），同时一个Client只能对应一个线程**，避免出现线程安全问题
- 无锁串行设计  
**串行在于消息处理尽可能在一个线程处理，避免了线程切换、竞争等带来的开销**  
**无锁在于volatile和CAS的使用**
- 高性能序列化框架  
采用谷歌的protobuf框架，可以扩展出自定义的高性能序列化框架
- 高性能拷贝  
    - Netty 的接收和发送ByteBuffer 采用DirectByteBuffer，**使用堆外直接内存进行Socket 读写，不需要进行字节缓冲区的二次拷贝**（如果使用传统的堆内存（HeapByteBuffer）进行Socket 读写，JVM 会将堆内存Buffer 拷贝一份到直接内存中，然后才写入Socket 中。）
    - Netty 的文件传输采用了transferTo()方法（来源于Java NIO方法），它可以直接将文件缓冲区的数据发送到目标Channel，避免了传统通过循环write()方式导致的内存拷贝问题
- 内存池
**基于对象池的 ByteBuf 可以重用 ByteBuf对象**，内部维护了一个内存池，可以循环利用已创建的 ByteBuf，提升内存的使用效率，**降低由于高负载导致的频繁GC**。

## 拆包黏包问题
![拆包黏包](https://upload-images.jianshu.io/upload_images/9727275-b000ba603482447e.png)

- **固定包长度**。客户端在发送数据包的时候，每个包都固定长度，比如1024个字节大小，如果客户端发送的数据长度不足1024个字节，则通过补充空格的方式补全到指定长度；
- 客户端在**每个包的末尾使用固定的分隔符**，例如\r\n，如果一个包被拆分了，则等待下一个包发送过来之后找到其中的\r\n，然后对其拆分后的头部部分与前一个包的剩余部分进行合并，这样就得到了一个完整的包；
- 将**消息分为头部和消息体，在头部中保存有当前整个消息的长度**，只有在读取到足够长度的消息之后才算是读到了一个完整的消息；
- 通过**自定义协议进行粘包和拆包的处理**。

## 通信协议的设计
![通信协议的设计](https://img-blog.csdnimg.cn/20190121162121180.png)

魔数的作用类似于**协议内的标识**，通过客户端与服务端魔数对比，我们就知道这组二进制数据是否属于当前通信协议。