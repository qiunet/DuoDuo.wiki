# `KcpNetty`
&emsp;&emsp;DuoDuo需要加入Udp的支持, 选择是业内大佬[韦一笑](https://www.zhihu.com/people/skywind3000)的Kcp, 能够在业务层面实现Udp的可靠传输! 大佬使用的C语言, 后续有其他作者实现了多种语言!  
&emsp;&emsp;Java版本有几个, 最终选择的`KcpNetty`. 因为`KcpNetty`实现是完美基于Netty的Loop来实现整个Kcp的Update驱动, 和DuoDuo也是最契合的一个!

## 为什么`KcpNetty`只设置一个`EventLoopGroup`
> Tcp的ServerBootStrap需要在group里面传入两个`EventLoopGroup`是因为Tcp服务端的监听需要两个步骤. 连接需要`ServerSocketChannel`和`SocketChannel`!