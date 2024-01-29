# RPC
## 背景
> RPC即Remote Procedure Call，是一种远程过程调用的方式，多采用Protobuf等IDL语言进行描述，然后自动生成对应的调用代码。
>
> DuoDuo RPC是基于需要在不同的server间请求获取数据而实现。因为可能有多个服务的，所以需要给出具体的ServerId，然后可以调用`RpcManager.rpcCall()`来异步获取数据。
>

## IRpcRequest 数据接口
所有需要使用rpc的方法都需要以IRpcRequest作为参数，然后返回一个数据。数据将会在调用后，通过ServerNode返回给调用方。<br />
***示例：***<br />

```java
    // 定义请求数据类
    public class TestRpcReq implements IRpcRequest {
    }
    // 定义调用方法
    public static long handler(TestRpcReq req){
    }

```
 ***调用：***<br />
 ```java
 int serverId = 1000;
 TestRpcReq req = TestRpcReq.valueOf();
 RpcManager.rpcCall(serverId, TestRpcHandler::handler, req, (rsp, err) -> {
    if (err != null) {
        logger.error("exception:", err);
        return;
    }
    // result value handler
 });
 ```

调用如果是本服serverId，会直接调用本服的方法，然后返回。
### IPlayer
> 如果一个请求数据实现了`IPlayer`, RpcManager 会自动将数据处理放到对应玩家的线程，从而实现数据的线程安全。