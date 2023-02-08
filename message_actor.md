# 角色接口 IMessageActor 
----
定义了一个角色应该具备的要素:
* 有自己的ID
* 可以发送消息
* 可以处理消息

目前DuoDuo内定的`MessageActor`:
* `CrossPlayerActor` 玩家跨服后的Actor
* `PlayerActor` 玩家本服的Actor
* `ServerNode` 服务器之间的Actor

### `ArgsContainer`
&emsp;&emsp;因为代码已经在DuoDuo中, 是不允许修改的, 需要额外的数据, 需要使用`ArgsContainer` 来携带! `ArgsContainer`是一个Map, 可以根据Key携带的泛型, 存放和返回对应类型的数据.

## [断线重连](reconnection)
&emsp;&emsp;断线重连是保证偶尔闪断后, 客户顿重新连接上来后, 在游戏的状态仍然保存着, 只需要重新下发数据恢复当前的状态即可! `ServerNode` 和 `CrossPlayerActor` 都是内网通讯, 网络状况良好, 默认不需要重连!    
&emsp;&emsp;由业务自己判断是否是断线重连(比如使用的secret key和上次对比是一样的), 如果是重连, 调用`UserOnlineManager.getInstance().reconnect()`来实现重连数据的切换! 如果返回值actor == null, 则表示重连已经失效!