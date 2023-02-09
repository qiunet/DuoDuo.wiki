# 为什么要用对象缓存
如果一个对象类在业务处理中, 创建销毁占用资源! 如果满足下面条件 那就可以使用对象池来管理!
* 作用域明确
* 生命周期明确
* 能够重用
* 能够提升性能或者节约资源

### 对象池有一些难点:
1. 存在异步线程回收
2. 最大活跃设定
3. 初始值设定

DuoDuo提供了两种对象池:
1. 肯定是本线程回收的对象 (`ThreadScopeObjectPool`)
2. 异步线程和本线程都可能回收的对象 (`ObjectPool`)
   

## 池示意图
![示意图](img/object_pool.png)

## 效果
优化百度的开源项目[jprobuf](https://github.com/jhunters/jprotobuf)后, 性能提升达到80%. [优化内容](https://github.com/jhunters/jprotobuf/pull/185)
![效果](img/object_pool_effect.jpg)



