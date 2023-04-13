# 服务节点及通讯
业务会存在多个服务进程, 服务进程与服务进程之间本身也会存在通讯的需求! DuoDuo 有提供`ServerNode`来处理这部分, 可以发送请求和抛出事件到指定的服务进程!

## 建立连接
![示意图](img/server_node_connect.jpg)

## 服务间事件
服务进程间通讯基本靠事件, 不需要定义协议!   
调用`ServerNode.fireCrossEvent(event)` 即可!

## Transaction
服务间事件是单向的, 如果有时候想像HTTP那种, 有对方的回应, 可以使用`TransactionManager.beginTransaction`, 有多种实现形式!