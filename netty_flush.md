# Netty flush 到底做了什么?
------
&emsp;&emsp;我们应该都熟悉Channel的两个API, `writeAndFlush`和`write`! 而`writeAndFlush`实际由两步组成`write`和`flush`! 那`flush`是做什么了呢? 
是否是把系统缓冲区的数据写出? 

## write
通过跟踪 `write`, 大体如下:  
`Channel.write` ->   
`ChannelPipeline.TailContext.write` ->   
`ChannelOutHander.invokeWrite` ->   
`ChannelPipeline.HeadContext.write` ->   
`AbstractChannel.AbstractUnsafe.write` ->   
`ChannelOutboundBuffer.addMessage`

## flush
flush也是类似流程, 只是最后拼加了doWrite把数据写入java原生的Channel:  

`Channel.flush` ->   
`ChannelPipeline.TailContext.flush` ->   
`ChannelOutHander.invokeFlush` ->   
`ChannelPipeline.HeadContext.flush` ->   
`AbstractChannel.AbstractUnsafe.flush` ->   
`ChannelOutboundBuffer.addFlush` ->   
`AbstractChannel.AbstractUnsafe.flush0` ->   
`AbstractChannel.AbstractUnsafe.doWrite`  

## ChannelOutboundBuffer
1. addMessage示意图
   
![示意图](img/addMessage.jpg)
2. addFlush示意图

![示意图](img/addFlush.jpg)
   
## flush 是否是flush系统缓冲区的数据? 
> 不是, `ChannelOutboundBuffer`是Netty自己维护的一个msg暂存区, 系统的缓冲区是指底层发送的数据对方没有确认接收, 保留的一个最大数据队列! 详细可以参考 KCP的实现!