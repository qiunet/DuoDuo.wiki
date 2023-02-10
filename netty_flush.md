# Netty flush 到底做了什么?
------
我们应该都用过Netty并且熟悉Channel的写有两个API, `writeAndFlush`和`write`! 而`writeAndFlush`实际由两步组成`write`和`flush`!