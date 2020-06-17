# JavaWeb
## Session和Cookie的区别
- session存储在服务端，是安全的；cookie存储在客户端，容易被篡改
- 单个cookie保存的数据不超过4k，而session保存数据没有大小限制
- session会占用服务端资源，所以可使用cookie保存一些不重要数据，减少服务端资源损耗

## Servlet
- 简介  
运行在web服务器上的一个小程序，用来接收和响应客户端的Http请求。

- 生命周期
当用户第一次访问servlet时，服务端会创建一个servlet实例，此时会执行servlet的init方法。任何一次http请求都会创建一个线程访问servlet的service方法。根据请求的不同方式，执行不同的doxxx方法。当servlet从服务端移除时，会执行servlet的destroy方法，释放实例资源。

## 