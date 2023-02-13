# redis 分布式锁

当分布式服务集群需要竞争进行某个操作时候, 就需要分布式锁介入. 现有的解决方案有不少, 比如: zookeeper, 数据库, 或者 redis!  
我们原本就有redis用来进行机器的注册, 所以我们采用的是redis的方式. 

## 阻塞
一般的锁都是有阻塞和非阻塞两个方式, 根据不同的使用场景使用不同的方式!

* `RedisLock`是DuoDuo做的阻塞版本, 没有获取到锁, 是会阻塞, 直到超时! `RedisLock`需要手动去释放锁, 可以在finally里面释放, 也可以使用try的新特性, 自动释放!

      RedisLock lock = RedisUtil.getInstance().redisLock(key)
      try {
          if (lock.lock()) {
              // do something
          }
      }catch(Exception e) {
        // handler exception
      }finally {
          lock.unlock();
      }

或者:

    try (RedisLock lock = RedisUtil.getInstance().redisLock(key)) {
    	if (lock.lock()) {
    	 	// do something
    	}
    }

* `IRedisUtil.asyncRedisLockRun(key, runnable)` 是DuoDuo的异步版本, 会每5毫秒去获取一次锁, 如果得到锁了, 就会执行指定的代码!

## 应用
1. 工会等公共数据, 可能存在从多个服务进程的修改请求.
2. 我们服务间通讯, 只想建立一条tcp连接. 这个时候, 谁先发起连接, 谁就需要获得锁, 直到整个连接建立完毕!
![示意图](img/server_node_connect.jpg)