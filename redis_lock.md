# redis 分布式锁

当分布式服务集群需要竞争进行某个操作时候, 就需要分布式锁介入. 现有的解决方案有不少, 比如: zookeeper, 数据库, 或者 redis!  
我们原本就有redis用来进行机器的注册, 所以我们采用的是redis的方式. 在DuoDuo中代码是`RedisLock`!

## 是否阻塞
`RedisLock`在DuoDou中是设定阻塞的