# `ChannelPipeline`是如何工作的? 
&emsp;&emsp;`ChannelPipeline`是跟`Channel`一一对应的, 保存一个包含`ChannelInboundHandler`和`ChannelOutboundHandler`的链表.  
&emsp;&emsp;在客户端Connect时候, 在`ChannelInitializer.initChannel()`进行初始化! 然后调用`ChannelHandlerMask.mask0`进行标识整理,方便后续的`AbstractChannelHandlerContext.findContextInbound()` 和 `AbstractChannelHandlerContext.findContextOutbound()`方法调用!

## 结构
![示意图](img/channel_pipeline.jpg)
&emsp;&emsp;接到消息时, 从Head开始调用`findContextInbound`, 一路执行到最后的`TailContext`. 发送消息是, 从Tail开始调用`findContextOutbound`, 一路执行到最后的`TailContext`. 