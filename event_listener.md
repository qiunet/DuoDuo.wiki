# 事件监听
&emsp;&emsp;很多时候, 会有一些事情需要通知到其它Service. 如果采用硬编码, 代码将会极其难以维护! 使用事件分发到各个service是一个不错的选择. 事件分发可以使各个逻辑解耦, 更加容易扩展!  
&emsp;&emsp; 例如: 登录, 分发登录事件后, 背包模块推送背包的数据, 任务模块推送任务的数据. 各个模块互不干涉, 都在自己的模块处理登录事情!

-----

## 事件数据 `IListenerEvent`
&emsp;&emsp;首先要定义一个事件, 需要实现`IListenerEvent`. 对象里面的数据是分发时候传入, 其它模块处理需要的! 具体数据由子类实现定义.


### 触发事件
&emsp;&emsp;事件的触发, 可以是调用事件对象的`fireEventHandler()`方法. 也可以自己去调用 `EventManager.fireEventHandler(IListenerEvent)`. 事件的调用是同步的. 如果需要异步处理, 需要自己添加对应逻辑. 例如: `PlayerActor.fireAsyncEvent()` 就是异步处理!

-----

## 模块监听处理 `EventListener`
&emsp;&emsp;在service中, 需要监听该事件, 这样, 事件被触发时候, 才会被调用到.  
在service中定义一个方法, 方法的参数是事件数据类. 在方法上加入注解 `@EventListener`即可. 

&emsp;&emsp;事件的监听有可能需要先后顺序, 某些模块需要先处理, 可以在`@EventListener` 中加入注解 `EventHandlerWeightType`. 会按照该枚举所注释信息的顺序进行调用. 

&emsp;&emsp; `@EventListener`可以设置调用次数 `limitCount`, 达到次数后, 会移除这个监听方法, 不再调用.



# 系统事件
列举一部分DuoDuo定义的事件:  
* `NewDayEvent` 每日零点触发
* `ServerStartupEvent` 启服触发
* `ServerShutdownEvent` 停服事件
* `ServerStartupCompleteEvent` 完全启动后的事件. 所有事情都准备好了.
* `ServerDeprecatedEvent` 服务器作废事件
* `ClientPingEvent` 客户端 ping的事件 

## 玩家事件
玩家的事件继承自`UserEvent`, 是在玩家的线程执行, 玩家事件包含玩家本身的对象. 