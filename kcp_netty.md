# `KcpNetty`
&emsp;&emsp;DuoDuo需要加入Udp的支持, 选择是业内大佬[韦一笑](https://www.zhihu.com/people/skywind3000)的Kcp, 能够在业务层面实现Udp的可靠传输! 大佬使用的C语言, 后续有其他作者实现了多种语言!  
&emsp;&emsp;Java版本有几个, 最终选择的`KcpNetty`. 因为`KcpNetty`实现是完美基于Netty的Loop来实现整个Kcp的Update驱动, 和DuoDuo也是最契合的一个!

## 为什么`KcpNetty`只设置一个`EventLoopGroup`
> &emsp;&emsp;Tcp的`ServerBootStrap`需要在group里面传入两个`EventLoopGroup`, boss 和 worker. 这是因为Tcp服务端的监听需要两个步骤. 建立连接和通过连接接收数据! 在原生Java中需要用到两个类, `ServerSocketChannel`和`SocketChannel`!  
> &emsp;&emsp;boss 负责连接的接入, 之后把 `SocketChannel`交互给worker线程池进行数据接收! 但是Udp只有一个`DatagramChannel`, 没有连接. 即使读取 写入使用多线程, 最终也是通过启动的那个`DatagramChannel`进行读写, 多线程只会增加切换成本!  
> 参阅: [https://github.com/szhnet/kcp-netty/issues/7](https://github.com/szhnet/kcp-netty/issues/7)

### 解决方案  
参阅: [https://github.com/szhnet/kcp-netty/issues/12#issuecomment-497557771](https://github.com/szhnet/kcp-netty/issues/12#issuecomment-497557771)


## 是否可以使用Kcp做所有业务的处理?
> &emsp;&emsp;UDP是没有连接状态的, 所以需要采用别的方法来间接管理会话.  
> &emsp;&emsp;KcpNetty 是使用`remoteAddress` 做key来管理Channel! 但是udp是无连接状态的, 系统不会跟踪remote address和保证其准确性!  
> &emsp;&emsp;kcp本身推荐使用 `conv` 来管理, 是一个int值. 理论上来讲, 我知道你的conv就能冒充你的身份进行请求.  
&emsp;&emsp;所以结论是: kcp仅仅适合用来做一些不重要数据的同步和其它数据的下发! 不推荐用来处理所有业务!