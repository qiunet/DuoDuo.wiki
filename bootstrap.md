# 服务启动

## [ClassScanner](class_scanner)

在启动前, 需要先调用[ClassScanner](class_scanner) 将准备工作准备好.

```java
ClassScanner.getInstance(ScannerType.SERVER)
.addParam(ScannerParamKey.SERVER_NODE_REDIS_INSTANCE_SUPPLIER, RedisGlobalUtil::getInstance)
.scanner("com.game.server");
```

这里需要把你的项目包前缀传入, 还有作为各个节点通讯中间的Redis.

## ServerBootStrap

&emsp;&emsp;ServerBootStrap 作为 DuoDuo启动类, 支持Tcp  Http  WebSocket  Kcp 等协议. 


&emsp;&emsp;**ServerBootStrap** 使用 `createBootstrap(Hook)` 创建实例. 使用`listener(ServerBootstrapConfig)` 监听服务, `listener`可以多次调用. 最后使用`await()` 实现服务主线程阻塞. 

## [Hook](server_hook)
&emsp;&emsp;Hook 既钩子, 指定部分参数, 在`ServerBootStrap` 会启动一个udp服务 , 接收来自本机的指令. 默认的指令有 **停服 服务器过期  热更新代码 热更新配置**, 以及一个`custom(string)` 实现自定义逻辑.


## `listener`
&emsp;&emsp;`listener` 可以传入一个`ServerBootStrapConfig`, 可以定制出各种协议监听. 目前支持一个端口同时支持**Http Ws Tcp Kcp**四种协议!

* ### [ServerBootStrapConfig](server_bootstrap_config) 
  &emsp;&emsp;`ServerBootStrapConfig.newBuild()` 需要传入端口和服务名, 之后可以根据需要, 进行定制. 大部分的参数都是默认的, 可以直接上线使用! 

  
* ### [IStartupContext](startup_context) 
  &emsp;&emsp;StartupContext 定义了一些DuoDuo运行过程中, 可能需要处理的情况, 比如异常如何处理. 比如每个客户端的请求都会判断是否可以处理.


## 示例
```java
BootstrapServer server = BootstrapServer.createBootstrap(hook);
  server.listener(ServerBootStrapParam.newBuild("游戏服",     ServerConfig.getServerPort())
  .setStartupContext(IStartupContext.SERVER_STARTUP_CONTEXT)
  .build())
  // 节点交互
  .listener(ServerBootStrapParam.newBuild("节点通讯",ServerConfig.getNodePort())
  .setStartupContext(IStartupContext.DEFAULT_CROSS_NODE_START_CONTEXT)
  .build())
.await();
```
