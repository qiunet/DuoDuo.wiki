# 请求处理

&emsp;&emsp;业务会将每一个请求都对应一个处理的`Handler`. 所有本服处理的handler都需要实现`IHandler`, 所有接收跨服请求的Handler都需要实现`ITransmitHandler`, 如果需要, 可以同时实现!

&emsp;&emsp;Handler 在玩家的线程执行, 所以是线程安全的. DuoDuo 没有类似Spring的拦截器功能, 可以通过设置一个Handler的父类来解决!


## 类型
* HTTP
  * string (`HttpStringHandler`)
  > request 和 response 都是字符串
  * json (`HttpJsonHandler`)
  > 实际是string类型的延伸, 最终json也是通过字符串交互!

    HTTP有同步和异步处理,分别是:  
    * IAsyncHttpHandler
    * ISyncHttpHandler
  
   Handler 需要额外实现上面的端口以得到对应的处理方式!


* 长连接(KCP WS TCP)
  > 所有的长连接都是继承相同的`PersistConnPbHandler`   
  > 客户端用哪一种连接协议, 都可以找到对应的`Handler`. 客户端如果发现Kcp断开, 也可以使用TCP来发送!

* 跨服Handler
    > 需要实现`ITransmitHandler`, DuoDuo会在网络层实现自动转发到玩家的跨服服务器!