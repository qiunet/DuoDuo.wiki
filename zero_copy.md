# 什么是零拷贝(zero copy)
![示意图](img/zero_copy.jpg)
 
> 我们说的零拷贝并非不拷贝, 因为从系统层面讲, `DMA`(Direct Memory Access)层面的COPY是**不可避免的**, 不可能实现真正字面意义的零拷贝!  我们说的零拷贝更多的指避免用户态和内存态之间的数据拷贝, 也就是图中虚线的部分!

## Netty的零拷贝主要体现在五个方面
* Netty的接收和发送`ByteBuffer`使用直接内存进行Socket读写，不需要进行字节缓冲区的二次拷贝。如果使用JVM的堆内存进行Socket读写，JVM会将堆内存Buffer拷贝一份到直接内存中，然后才写入Socket中。相比于使用直接内存，消息在发送过程中多了一次缓冲区的内存拷贝。  
* Netty的文件传输调用`FileRegion`包装的`transferTo`方法，可以直接将文件缓冲区的数据发送到目标Channel，避免通过循环write方式导致的内存拷贝问题。  
* Netty提供`CompositeByteBuf`类, `可以将多个ByteBuf合并为一个逻辑上的ByteBuf`, 避免了各个ByteBuf之间的拷贝。`DuoDuo`中, 是采用该方式将**Header和Body**的`ByteBuf`组合一起的!  
* 通过wrap操作, 我们可以将`byte[]`数组、`ByteBuf`、`ByteBuffer`等包装成一个Netty ByteBuf对象, 进而避免拷贝操作。  
* `ByteBuf`支持`slice`操作，可以将`ByteBuf`分解为多个共享同一个存储区域的`ByteBuf`, 避免内存的拷贝。

