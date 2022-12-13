# 停服
&emsp;&emsp;游戏停服采用向[钩子](server_hook)发送消息的方式停服. 不建议直接杀进程, 有很多内存数据可能来不及落地处理丢失.

## 方式
&emsp;&emsp;有三种方式能够暂停或者停止服务, 可以根据自己业务看看那种合适!
* Close
  > 关闭玩家的请求, 玩家的所有请求都会被拦截!
* Deprecate
  > 会设置该服为废弃过期, 在Redis删除该服的信息. 新玩家不会被分配到该服. 
  会给玩家发送一个协议`PlayerReLoginPush`, 客户端可以根据业务重新登录, 
  会被分配到别的服务器!  
  等服务玩家为0 , 该服会被shutdown.
* Shutdown
  > 直接关停服务器. 结束进程. 


## 事件
&emsp;&emsp;服务器的操作会触发对应的事件, 各个模块如果有需要, 请监听事件做出响应的处理.
* close `ServerClosedEvent`
* deprecate `ServerDeprecatedEvent`
* shutdown `ServerShutdownEventData`
