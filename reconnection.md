# 断线重连
断线重连主要指连接主要指连接 A, 在客户端和游戏服断开后, 客户端在一定时间重新连接上来, 服务器和客户端要还原到断线前的场景最新状态.  

长连接断开时候, 会有个[cause](https://github.com/qiunet/DuoDuo/blob/master/FlashHandler/src/main/java/org/qiunet/flash/handler/netty/server/constants/CloseCause.java)用来判断是否可以重连. 可以重连的断开, 服务器会保留该`PlayerActor`以及关联的跨服`session`状态, 等待10分钟! 如果10分钟没有重登录, 就会销毁该`PlayerActor`.

断线会触发 `PlayerBrokenEvent`, 重连上来会触发`PlayerReconnectEvent`!

![断线重连示意图](img/reconnection_illustration.jpg)

## 原理
重连是将新的PlayerActor的DSession替换到老的PlayerActor(如果有)里面. 相关的Message和各种绑定数据都加过来, 并销毁新的的PlayerActor.  
如果业务判断该登录是断线重连, 则需要调用`org.qiunet.flash.handler.common.player.UserOnlineManager#reconnect` 进行替换!  

如果重连失效, 需要推送对应错误码或者推送协议: ReConnectInvalidPush, 此时客户端需要重新走正常登录流程.
![断线重连原理](img/reconnection_theory.jpg)

## 判定
断线重连的判定由业务判定, DuoDuo只负责提供reconnect方法.  我自己业务是`LoginReq`的一个随机码来判断, 登录Http登录服会刷新这个码! 客户端如果是断线重连, 不会再去Http登录服请求, 而是直接使用最开始下发的IP  PORT直接连接.
![断线重连流程](img/reconnection_process.jpg)