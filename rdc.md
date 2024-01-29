# RDC
## 背景
> RDC即Remote Data Call，是一种远程数据调用的方式，是模仿RPC写的，有点类似HTTP的请求响应，请求响应数据类分别要实现对应指定的接口。
>
> DuoDuo RPC是基于需要在不同的server间请求获取数据而实现。因为可能有多个服务的，所以需要给出具体的ServerId，然后可以调用`RdcManager.beginRdc()`既可。
>

## 数据接口
### IRdcRequest
所有需要使用rdc请求的都需要以`IRdcRequest`作为参数，然后返回一个数据。数据将会在调用后，通过ServerNode返回给调用方。<br />
***示例：***<br />

```java
    // 定义请求数据类
    public class TestRdcReq implements IRdcRequest {
    }
```
### IRdcResponse
所有Rdc的响应数据需要封装为`IRdcResponse`对象。
***示例：***<br />

```java
    // 定义响应数据类
    public class TestRdcRsp implements IRdcResponse {
    }
```

 ***调用：***<br />
 ```java
 int serverId = 1000;
 TestRdcReq req = TestRdcReq.valueOf();
 RdcManager.beginRdc(serverId, req, (rsp, err) -> {
    if (err != null) {
        logger.error("exception:", err);
        return;
    }
    // result value handler
 });
 ```


调用如果是本服serverId，会直接调用本服的方法，然后返回。

### IPlayer
> 如果一个请求数据实现了`IPlayer`, RdcManager 会自动将数据处理放到对应玩家的线程，从而实现数据的线程安全。

## 处理对象（DRdc）
目标服务器收到`IRdcRequest`后，会在Handler中封装一个`DRdc`对象，对象可以放到任意线程去执行，调用`DRdc.handler(IRdcRequest req)` 即可。

对象的handler有2秒超时设置，不能在`handler`执行等待操作。