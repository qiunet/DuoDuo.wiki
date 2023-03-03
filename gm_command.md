# gm命令
&emsp;&emsp; 业务中, 很多时候, 需要通过非正常途径操作数据, 比如 **加钱**, **背包清空**等! 这种需要在业务之外, 有一套代码可以执行这些操作, 并且在生产环境拒绝这个服务!  
&emsp;&emsp;DuoDuo是通过[`ClassScanner`](class_scanner)搜集了业务所有的GM命令, 然后客户端通过指定的协议( `GmCommandIndexReq`)得到所有协议的描述以及参数类型等信息. 客户端组装一个GM命令的所有信息后, 可以通过协议(`GmCommandReq`)请求服务器执行GM命令! 

## 定义
### 格式
``` java
@GmCommand(commandName = "设定某个任务进度")    /* 标识是一个gm命令*/
public IGameStatus setTargetProgress(  
PlayerActor player,                           /* 第一个参数必须是PlayerActor */
@GmParamDesc(value = "任务ID") int targetId,  /* 参数必须有GmParamDesc给客户端显示 */
@GmParamDesc(value = "要重置的进度") int val
){
    // 必须有返回 IGameStatus
    return IGameStatus.SUCCESS;
}
```

## 使用
### 客户端
&emsp;&emsp;客户端通过`GmCommandIndexReq`得到所有gm命令, 然后自行展示. 自行组装参数请求`GmCommandReq`即可.

### DTools
&emsp;&emsp;DTools 可以操作给指定服务的所有用户发送GM指令. 也可以登录某个用户后, 进行GM操作. 界面如下:  
![GM命令](img/GmCommand.png)
![批量登录](img/GameLogin1.png)