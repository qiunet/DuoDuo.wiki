# 钩子程序

> 钩子程序是作为跟随服务一起启动的一个udp监听, 仅监听本机udp连接. 钩子默认了几个命令处理, 也支持自定义.

## 钩子接口

* **[关停服务](server_shutdown)** `getShutdownMsg`
  > 关闭整个虚拟机
* **热更配置** `getReloadCfgMsg`
  > 配置数据热更新 
* **废弃服务** `getDeprecateMsg`
  > 从LB移除本机信息, 新玩家不再分配到该机器.   
   给所有当前在线玩家推送`PlayerReloginPush` 通知择机重新登录.  
   当该机器玩家降低至0时候, 关停服务.
* **停止服务** `getServerCloseMsg` 
   > 不再任何接收请求.  
* **热更代码** `hotswapMsg`
   > 热更新部分class. 更的代码需要符合热更的[规范](https://docs.oracle.com/javase/8/docs/api/java/lang/instrument/Instrumentation.html#redefineClasses-java.lang.instrument.ClassDefinition...-). 
   >>  The redefinition must not add, remove or rename fields or methods, change the signatures of methods, or change inheritance
* **自定义** `custom`
  > 通过传入的命令. 自己去定义逻辑. 


  ## 入口
    `BootstrapServer.sendHookMsg(port, msg)` 在main中往钩子的端口发送msg即可!  
    linux系统下, 也可以使用命令`echo 指令 | nc -u 127.0.0.1 hookPort` 来发送对应的指令
    