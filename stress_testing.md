# 压力测试

&emsp;&emsp;压测能及时的发现业务中的隐患, 能够提前知道游戏大概的承载, 以便运维根据玩家数据进行机器增减! DuoDuo使用的行为树模拟玩家的操作, 机器人(Robot)每m毫秒进行一次决策, 从根节点开始根据各种条件, 选择一个行为(IBehaviorAction)进行.

## 准备
引入jar包:  

    <dependency>
        <groupId>io.github.qiunet</groupId>
        <artifactId>GameTest</artifactId>
        <version>${duoduo.version}</version>
    </dependency>

在server.conf加入如下配置

    robot: {
        // 数量
        count: 1
        // 是否日志, 打印每一步决策详细
        log: true
        // tick间隔时间 (毫秒)
        tick: 1000
        // Robot创建间隔毫秒
        interval: 150
        // 监听端口
        hook: 15050
    }

## Robot
&emsp;&emsp;机器人是执行行为树的最小单位, 用来模拟一个玩家. 所以压测需要逐步放入多个玩家, 直至到达系统的性能极限!   
&emsp;&emsp;首先压测系统会按照配置每`interval`放入一个Robot, 直到达到`count`数. 机器人每`tick`毫秒进行一次决策, 从`BehaviorRootTree`开始进行计算!
&emsp;&emsp;机器人需要数据, 可以保存一份Root数据到`Robot`的`ArgsContainer`, 之后所有的数据保存该对象里面!

## Response
&emsp;&emsp;响应是服务器下发的数据, 需要新建对应的方法监听. 方法需要在`Action`内, 方法的参数为响应的`IChannelData`, 方法仅有一个参数. 需要加注解`@TestResponse`. Robot会把响应分发到对应的方法. 


## Action
&emsp;&emsp;玩家的每个行为都是一个`Action`, `Action`继承自`BaseRobotAction`,能实现获取Rotot, 执行Action的具体逻辑(这里为请求), 或者继续等待(请求仍然在处理)! 每个Action必须满足条件才会执行, 然后需要监听`Action`对应的响应, 修改Robot数据, 最终改变条件, 达到一直推进下去的目的!  
&emsp;&emsp;`Action`大部分协议需要等到响应才能继续, 否则就是`RUNNING`状态, 这个需要了解!


## IBehaviorBuilder
&emsp;&emsp; 每个模块需要有个`IBehaviorBuilder`, 该Builder的目的是通过行为树的Executor组合和嵌套各个Action. 每个Executor也有自己条件. 最终组成的一个 root tree `BehaviorRootTree`! Root tree 的每次tick都会按照Executor的逻辑选择子Node并执行!

## 入口
`StressTestingServer.scanner("com.game.server").startup()`  
scanner 方法传入需要扫描的包名前缀即可!

## 钩子
&emsp;&emsp; 启动后, 如果人数上限到达了, 没有达到服务器的极限性能. 此时如果修改配置重启, 会需要经过漫长的一段时间(比如5000人, 每秒3人 需要27分钟到达最高人数).
GameTest 提供了钩子监听程序, 可以通过钩子发送指令继续加人! 发送接口为:`StressTestingServer.sendHookMsg(msg)`  

|指令|描述|示例|常量值|
|---|---|---|---|
|`AddRobot 数量` |表示需要加的人数|AddRobot 20| `StressTestingServer.ADD_ROBOT`|
| `Stop` |停止压测| Stop |`StressTestingServer.STOP`|