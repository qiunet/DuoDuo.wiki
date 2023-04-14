# 角色接口 IMessageActor 
----
定义了一个角色应该具备的要素:
* 有自己的ID
* 可以发送消息
* 可以处理消息

## `MessageActor`
* `CrossPlayerActor` 玩家跨服后的Actor
* `PlayerActor` 玩家本服的Actor
* `ServerNode` 服务器之间的Actor


`CrossPlayerActor` 和 `ServerNode` 都是通过服务器之间的 `node_port`进行通讯.`CrossPlayerActor`采用的共享Channel的方式. `ServerNode`是单独一个`Channel`, 可能处理时候, 有些不一样!  
在服务启动后, 仅需要知道对应服务器的 `serverId`即可连接过去. 

## 离线玩家
当一个玩家离线后, 我们也有需要修改获取数据的需求. 这时候, 就需要`OfflinePlayerActor`来操作了! 离线的玩家仅可以获取更新数据, 接口API是的`IPlayerDataLoader`. 离线玩家的数据是只读的!  

### 离线玩家写入数据处理:
建议对离线玩家数据操作先写入到一个数据表, 在玩家登录时候, 读取该表进行数据处理操作. 


