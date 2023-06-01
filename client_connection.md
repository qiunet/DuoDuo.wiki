# 客户端连接

> 服务器支持 `TCP`、`KCP`、`WebSocket`、`Http`. 4种协议类型, 其中`Http`为短连接, 其它都为长连接协议类型!   
>  服务器长连接协议使用`protobuf`格式进行序列化和反序列化.
![示意图](img/login_illustration.jpg)

#### **连接鉴权**
> TCP的第一个协议, 一定是`ConnectionReq`, 只有等到`ConnectionRsp`才能发送其它协议.   
>
> 长连接登录响应后, 属于鉴权用户. 很多协议需要已鉴权的客户端才能访问. 只有极少数协议(登录  心跳等). 客户端最好是有个是否鉴权的字段, 除了登录协议其它协议都需要鉴权才会发送!  
> 
> 客户端的连接先保存到一个队列, 这样, 可以在链接失效后, 统一对现有的请求处理. 请求不会错误的请求到新的连接. 例如如果, 连接异常, 部分不重要的协议, 都可以清理掉. 
> 
> 可以有一个基准协议`LoginRsp`, 只有收到这个协议, 才会发送队列的协议.
>
> 服务器会在长连接建立后, 给出20秒时间等待后续的请求, 如果没有请求, 服务器会终止该连接! 如果没有鉴权成功, 也会断开该连接!
>
> 客户端的保活心跳, 建议设置为`30`秒, 不要超过1分钟. 避免路由清理了端口映射关系.


## 登录服
登录服一般是Http服务器, 作为给玩家分配长连接服务器的服务, 有负载均衡的作用.
登录服会返回长连接服务的`IP`和`端口`以及`player_id`!

## 连接协议
长连接类型需要在连接后的第一个协议请求`ConnectionReq`, 其中的值内容为客户端的`player_id`就行, 以便服务器处理断线重连!
断线重连时候, 新建的连接, 也是必须先请求`ConnectionReq`.



## 连接断开
服务器断开的连接会有`PlayerLogoutPush`推送. 包含一个`cause`用来判断断开的原因. 具体查看[`CloseCause`](https://github.com/qiunet/DuoDuo/blob/master/FlashHandler/src/main/java/org/qiunet/flash/handler/netty/server/constants/CloseCause.java)枚举!    
一般客户端会根据cause, 做出不同的处理.