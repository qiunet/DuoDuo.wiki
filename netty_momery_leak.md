# Netty怎么侦测ByteBuf内存泄露? 
ByteBuf是采用引用计数的方式进行泄露侦测的, 在回收时候, 如果计数`refCnt == 0`则表明使用正常, `refCnt != 0` 则表示有内存泄露!

## 侦测
### 侦测等级 
* DISABLED 禁止
* SIMPLE Netty默认 大概1%的ByteBuf会进行侦测
* ADVANCED 大概1%侦测并记录调用栈
* PARANOID 100%侦测并记录调用栈
  
### 设置方式
Netty提供了两种方式设置侦测等级   
1. 代码内置
   > `ResourceLeakDetector.setLevel(Level)`
2. 系统属性设置
   > `-Dio.netty.leakDetection.level=${Level}`

### 其它参数
* `-Dio.netty.leakDetection.targetRecords=${number}`
  > 可以设置可以追踪的调用栈, 在出现问题后, 可以调大该值方便追踪!
* `-Dio.netty.leakDetection.samplingInterval=${正整数}`
  > 调整 `SIMPLE` `ADVANCED` 的侦测概率(默认128), 数越小, 概率越大!

## 原理
`ByteBufAllocator`在分配一个`ByteBuf`时候, 根据`Level`和`samplingInterval`(在`ResourceLeakDetector.track0`)来生一个`SimpleLeakAwareByteBuf`或者`AdvancedLeakAwareByteBuf`!

`SimpleLeakAwareByteBuf`和`AdvancedLeakAwareByteBuf`是继承自`WrappedByteBuf`, 相当于一个装饰类, 然后在主要的操作进行记录!
