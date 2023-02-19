# `kcp`是如何保证可靠的?
## UDP
UDP 是属于传输层的一种协议, 处于OSI模型第四层. 它为上层提供了一种无需建立连接就可以发送封装的 IP 数据包的方法! 其主要的应用场景有`DNS , NFS, TFTP`等!
### UDP 特点
* 无连接 (没有3次握手和4次挥手)
* 不保证传输可靠性
* 帧头内容更少
* 没有拥塞控制
* 无序


## `kcp`
`kcp`是大佬[韦一笑](https://www.zhihu.com/people/skywind3000)基于UDP在应用层纯算法实现的一种一个快速可靠协议! 能以比 TCP 浪费 10%-20% 的带宽的代价，换取平均延迟降低 30%-40%，且最大延迟降低三倍的传输效果!

### `kcp`帧数据结构
![数据结构](img/kcp_frame_struction.jpg)
* conv: 连接标识。
* cmd: Command。
* frg: 分片数量，表示随后还有多少个报文属于同一个包。
* wnd: 发送方剩余接收窗口的大小。
* ts: 时间戳。
* sn: 报文编号。
* una: 发送方的接收缓冲区中最小还未收到的报文段的编号。也就是说, 编号比它小的报文段都已全部接收。
* len: 数据段长度。
* data: 数据段. 只有数据报文会有这个字段。

### 如何保障可靠性
![示意图](img/kcp_illustration.jpg)

发送流程
1. 应用层调用 `send`, 数据根据`mss`分包后, 保存到``sndQueue``
2. `Channel`通过`NioEventLoop.schedule`调用`kcp`.`update`
3. `kcp`中`update`首先调用`flush`
4. `kcp`中`flush`先从`ackList`中读取, 回复已收到的`sn` 和` ts`
5. `kcp`中`flush`根据`probe`值判断是否需要回复`CWIN` 和` WA`
6. `kcp`中`flush`将`sndQueue`中的数据封装为`Segment`. 编入`sn = sndNxt++`
7. `kcp`中`flush` 筛选出来几种情况(超时包  未超时但`fastack`超出的包   新包), 然后调用应用层的output发出
   
 接收流程
1. 应用层收到数据后, 调用`kcp.input`
2. `kcp`解析`una`字段, 并清理`sndBuf`里面sn小于una的包
3. 如果是`ack`类型, 根据sn字段清理`sndBuf`对应的包
4. 如果是`data`, 记录`sn`和`ts`到`ackList`
5. 将数据压入`rcvBuf`, 然后根据`rcvNxt`对比. 把正确的序列包扔到`rcvQueue`, 方便应用层`recv`调用!

## 总结
1. `kcp`会维护一个发出去的包的列表, 收到ack才会删除! 每次update都会判断列表里面的包是否需要重传, 所以能保证可靠性!
2. `kcp`的`rcvNxt`能保证放到`rcvQueue`的包是有序的. 从而应用上层取到数据也是发送方的顺序
3. `kcp`会将发送的大包按照`mss`拆分成小包, 保证通过率. 
4. `kcp`的包头会在udp基础上额外增加了不少东西, 然后拆分小包, 所以正常情况, 包体会大一些.
5. `kcp`会通过`ack`的`sn`和 `una`来判断对方是否收到包