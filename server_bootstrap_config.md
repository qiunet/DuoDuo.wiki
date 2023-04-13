# 服务启动配置
-----
&emsp;&emsp;启动服务器代码中, 给`BootstrapServer.listener()`的参数配置. 支持一个端口, 四种协议.使用`ServerBootStrapConfig.newBuild(serverName, port)`获得Builder, 然后可以在Builder里面set自己需要的协议配置对象

## 支持参数
* protocolHeader 自定义协议头 默认 `DefaultProtocolHeader`
* readIdleCheckSeconds 读闲置秒数
* maxReceivedLength 最大包长度. 
* startupContext 启动上下文对象
* encryption 是否加密
* banHttpServer 不允许http服务

## 支持协议
* Http (`HttpBootstrapConfig`)
  > &emsp;&emsp;Http的配置除公共参数外, 目前就一个 `gameURIPath` 默认是 `/f`. 表示如果uri是`/f`则会先读取`ProtocolHeader`, 然后根据header的protocolId进行处理.其它按照普通的http, 查找是否有对应的uri Handler来处理.
* WebSocket
  > WebSocket 使用的Http的配置, 需要在配置里设置 `websocketPath` 参数.
* Kcp(`KcpBootstrapConfig`)
  > Kcp因为使用UDP监听, 需要配置多端口. 所以Kcp的配置由如下参数:  
  >
  >    1. portOffset 端口在主端口偏移数  默认: 0   
  >    2. portCount 监听端口数  默认: 1个 linux系统为cpu个数  
  >    3. kcpParam 可以对Kcp的各个参数定制.  
  >  
  >   例如: `ServerBootStrapConfig`使用的8888端口, 偏移100的话, kcp的端口是从8988开始往后数`portCount`个!  

* Tcp (`TcpBootstrapConfig`)
  > Tcp 只有一个方法 `setUdpOpen(KcpBootstrapConfig)`, 表示服务部分协议用到Kcp, Kcp的ConvId会使用`KcpTokenReq`进行协商给到! 然后请求`KcpBindAuthReq`进行绑定!


