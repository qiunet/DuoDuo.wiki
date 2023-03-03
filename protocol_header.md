# 协议头(ProtocolHeader)
![示意图](img/protocol_struction.jpg)
&emsp;&emsp;协议头是每个协议都会有的数据, 会在一个协议的最前面, 里面一般会包含长度和协议ID.以备后续解析该数据使用!  协议头长度固定, 所以需要知道协议头的长度, 只有可读数据长度满足了头长度, 才能进行下一步.  
&emsp;&emsp;业务的各种需求也会产生协议头定制的需求, 比如安全, 省流量, 防重复点击等. 


## 协议头阶段
&emsp;&emsp;协议头分为3个阶段:  
1. 连接接入
   > 一个连接的建立, 必须验证魔数, 校验是否是自己的包. 有时候还需要为后面的包指定序列数!
2. 普通请求
   > 连接建立后的请求包. 可以没有魔数校验了. 但是可能增加其它校验.
3. 响应
   > 字面意义的请求和推送, 发送给客户端, 可以简单的长度和协议ID就行. 

## 协议接口 IProtocolHeader
&emsp;&emsp;接口分为**server** **client**两个角色, 根据阶段区分了 `in` 和 `out`,分别代表站在角色角度, 这个包的流向! 所以有6个主要的接口方法.  


*  serverConnectIn   `// connect 只有client to server` 
*  clientConnectOut  
`// request`
*  serverNormalIn
*  clientNormalOut  
`// response push`
*  clientNormalIn
*  serverNormalOut

分别会返回6个接口, 都是按照以上命名规则命名, 实际在实现时候是3个类, 只是为了在接口中, 命名更清晰规范.
 
6个接口为:  
* IConnectInHeader
* IConnectOutHeader
* IServerInHeader
* IClientInHeader
* IServerOutHeader
* IClientOutHeader
  
在实现过程过可以理解为下面3种:  
- ConnectHeader implements IConnectInHeader, IConnectOutHeader
- ReqHeader implements IServerInHeader, IClientOutHeader
- RspHeader implements IClientInHeader, IServerOutHeader

DuoDuo有实现了几组ProtocolHeader, 会根据启动时候传入的port对比server.conf 进行自动选择. 

## 实现的ProtocolHeader
* DefaultProtocolHeader 对外默认的协议头.有重放攻击校验且普通请求不带魔数, 节省流量.
* CrossProtocolHeader 游戏服和玩法服的通讯协议头,基于内网, 不考虑流量问题!
* ServerNodeProtocolHeader 服务器和服务器之间通讯协议头.