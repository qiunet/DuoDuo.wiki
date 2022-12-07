# 启动上下文

IStartupContext 是一个接口, 具体用来指定这个服务启动后, 是哪个[角色](message_actor)处理消息, 以及异常如何处理, 每次请求有个拦截!  

目前有如下方法: 
* userServerValidate
  > 用户的每次请求都会调用, 返回false, 服务器不处理该请求
* buildMessageActor
  > 构造角色的MessageActor
* exception
  > 异常的处理

## 默认StartupContext
* `IStartupContext.DEFAULT_CROSS_NODE_START_CONTEXT`
  > 对应的`ServerNode`的StartupContext
* `IStartupContext.DEFAULT_CROSS_START_CONTEXT`
  > 对应的`CrossPlayerActor`的StartupContext
* `IStartupContext.SERVER_STARTUP_CONTEXT`
  > 对应的`PlayerActor`的StartupContext, 会在服务器Hook收到Close信号, 停止玩家的请求处理!