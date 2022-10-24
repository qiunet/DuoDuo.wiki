# 服务启动

## [ClassScanner](ClassScanner)

在启动前, 需要先调用[ClassScanner](ClassScanner) 将准备工作准备好.

```
ClassScanner.getInstance(ScannerType.SERVER)
      .addParam(ScannerParamKey.SERVER_NODE_REDIS_INSTANCE_SUPPLIER, RedisGlobalUtil::getInstance)
      .scanner("com.xy.game");
```

这里需要把你的项目包前缀传入, 还有作为各个节点通讯中间的Redis.

## ServerBootStrap

```java
BootstrapServer server = BootstrapServer.createBootstrap(hook);
			server.tcpListener(TcpBootstrapParams.custom()
							.setStartupContext(IStartupContext.SERVER_STARTUP_CONTEXT)
							.setPort(ServerConfig.getServerPort())
							.setServerName("游戏服")
							.setEncryption(false)
							.setUdpOpen()
							.build())
					// 节点交互
					.tcpListener(TcpBootstrapParams.custom()
							.setStartupContext(IStartupContext.DEFAULT_CROSS_NODE_START_CONTEXT)
							.setPort(ServerConfig.getNodePort())
							.setServerName("节点通讯")
							.build())
					.await();
```

## Server.conf
