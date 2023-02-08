# 跨服服务

玩家分布在不同的服务进程, 但是可能需要到某个公共的服务进行一些玩法, 玩家需要从自己的服务进程到跨服进程的通讯即跨服服务!

## 跨服连接
服务id是标识服务进程的id, 参考[server.conf](server_conf)! 玩家需要调用`PlayerActor.crossToServer(int serverId)`来进行跨服到指定的serverId!

## 跨服请求
需要跨服处理的请求需要实现 `ITransmitHandler` 接口, DuoDuo会转发请求到跨服服务进程!   
业务中, 很多时候是本服和跨服都需要处理请求, 继承`BasePbTransmitHandler`实现Handler是一个不错的选择! DuoDuo会根据是否是跨服状态进行分发!

## 跨服事件
`PlayerActor` 和 `CrossPlayerActor`是都实现了接口`IPlayerFireEvent`, 可以触发本服事件和跨服事件! 