# PooledByteBufAllocator 如何工作的?
## 简介
&emsp;&emsp;`PooledByteBufAlloctor` 是`Netty`进行`ByteBuf`分配的主要类, 其通过`PoolThreadLocalCache` 持有的`PoolArena`对象, 会持有若干个`PoolChunk` 来进行内存的分配和回收!   
&emsp;&emsp;为了更加细化的管理好各个大小的内存分配, `PoolChunk`通过将一个大的内存块(默认16M), 进行各种切割细分成若干个`PageSize`(默认8192)大小, 然后通过`PoolSubpage`管理比较小的内存分配! 较大的通过`PoolChunk`直接分配! 超出`PoolChunk`分配大小的, 直接分配后, 不进行缓存!  
&emsp;&emsp;可以通过下面简单示例的代码跟踪进入`Netty`, 也可以固定使用几个`capacity`, 观察`Netty`进行大内存和小内存的分配规则!
````java
public class Test {

   @org.junit.jupiter.api.Test
   public void test() {
      int capacity = ThreadLocalRandom.current().nextInt(1, 1024 * 1024 * 10);
      ByteBuf byteBuf = PooledByteBufAllocator.DEFAULT.directBuffer(capacity);
      byteBuf.release();
   }
}
````
## 整体结构
`PooledByteBufAlloctor`主要用到了如下几个类:  
* `PooledByteBufAlloctor`
* `PoolArena`
* `PoolChunk`
* `PoolSubpage`
* `PoolChunkList`
### 结构图
![PooledByteBufAlloctor](img/pooledByteBufAlloctor.png)

## PooledByteBufAlloctor
 ### 默认值
 	- 构造参数:
		- nHeapArena    默认 cpu核数 x 2
		- nDirectArena  默认 cpu核数 x 2

	- smallCacheSize    默认 256
	- normalCacheSize   默认 64
	- pageSize          默认 8192
	- maxOrder          默认11
	- chunkSize         pageSize << maxOrder  也就是16M
	- pageShifts        31 - pageSize 二进制头前0的数量 默认就是13

### 定时回收
trimCurrentThreadCache() 
> 将当前`PoolThreadLocalCache` 缓存的`ByteBuffer` 释放回`PoolArena`! 默认不开启, 需要打开参数, 


## PoolArena

### new[heap/direct]Buffer(分配)
![分配流程](img/pooled_bytebuf_alloctor.png)
### 回收(release)
![分配流程](img/bytebuf_release.png)



## PoolChunk
&emsp;&emsp; `PoolChunk` 是分配一个`chunkSize(默认16M)`的内存,  `PoolChunk`会将该内存切割为大小不等的多个小内存, 具体规则为: 前`8`个为`16`byte, 第`9`个从`32`开始, 每4个以前面值*2往后分配 **(32, 64, 128, 256, ... 1048576, 2097152)**, 直到正好将16M分配完毕. 分配的结果保存在 `PoolArena` 的`sizeIdx2sizeTab`!

### 内存储存结构
![memory_constructor](img/PoolArena_Chunk.png)



## PoolChunkList
&emsp;&emsp;PoolArena 里面定义了6个`PoolChunkList`呈链表结构, 分别代表可以存放容量0% ~ 24%, 25% ~ 50% ... 75% ~ 100%的`PoolChunk`.  当一个`PoolChunk`添加或者容量变动时候, 链表会判断剩余容量, 将   `PoolChunk`转移到对应的`PoolChunkList`中! 

````java
// 添加时候. 判断容量
// 如果容量区间不是本 PoolChunkList, 则转到下一个 PoolChunkList
void add(PoolChunk<T> chunk) {
    if (chunk.freeBytes <= freeMinThreshold) {
        nextList.add(chunk);
        return;
    }
    add0(chunk);
}
````

## PoolSubpage分配方式
&emsp;&emsp;当请求一个ByteBuf时候, 传入一个`capacity`
1. 首先通过计算, 得出`sizeIdx` , 如果小于`smallMaxSizeIdx`继续.
2. Netty 会先找出大于`capacity`的在`sizeIdx2sizeTab`中的最小值`a`! 
3. 寻找`pageSize`和`a`在`pageIdx2sizeTab`的最小公倍数`b`!
4. `PoolSubpage`的总容量为`b`, 可以分配`b / a`个ByteBuf!

### 分配示例
例如我们要分配一个`10000`大小的ByteBuf
1. 计算得出`sizeIdx` 为 `32`, 分配类型为: `smallSize`, 需要`PoolSubpage`!
2. 计算出来`a`值为 `10240`
3. 计算出来`b`值为 `40960` 占用`5`个`page`
4. Netty分配一个`40960`的`PoolSubpage`, 里面可以分配4个`10240`的`element`
5. 把`bitmap`的第一位设置为已用!
6. 更新`handle`到`PoolChunk`


### bitmap
`PoolSubpage` 大小为`n`个`page`, 包含N个`element`(`2^N`大小), 如果是分配`16Byte`的`element`时候, 一个page能够分配`8192 / 16 = 512`个`element`! bitMap是用位运算的方式来记录这里面哪些`element`已经被使用! `512`需要`8`个long才能记录完整!

