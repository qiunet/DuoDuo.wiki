# `ClassScanner`

&emsp;&emsp; 类的扫描, 会将`classpath`下面的类分门别类的整理好. 之后, 将自身作为参数, 传递给各个`IApplicationContextAware`处理. 作用相当于处理服务启动的所有准备工作.  
&emsp;&emsp;目前业务不需要使用`ClassScanner`和`IApplicationContextAware`, 所有逻辑通过对应事件驱动!

## `ClassScanner.getInstance()`
&emsp;&emsp;`ClassScanner` 为单例模式, `getInstance`时候.传入`ScannerType`数组.
`ClassScanner`会根据传入的type扫描对应的 `IApplicationContextAware`

## 扫描类型 `ScannerType`
&emsp;&emsp;可以只处理有限的几个 `IApplicationContextAware` . 一般测试和部分特殊功能使用. 实际中, 使用`ScannerType.SERVER` 即可!

## `IApplicationContextAware`
&emsp;&emsp;可以理解为一个启动处理的单元, 在这个里面处理一件事情. 每个这样的单元包含一个Type 和 一个order. order默认为0, 表示没有优先级.  
&emsp;&emsp;`IApplicationContextAware`会被`ClassScanner`调用, 被调用的方法为 `setApplicationContext(IApplicationContext context, ArgsContainer argsContainer)` 参数的前者为ClassScanner. 后者为外部传入的参数.

## 处理顺序
`order()`越大越靠前!  

&emsp;&emsp;如果有的 `IApplicationContextAware` 需要作为基础模块, 先加载出来. 需要实现并调大 `order()`方法返回值. 返回值默认为`0`. 

## 参数传入
&emsp;&emsp;`ClassScanner` 可以通过 `addParam` 传入一组参数, 参数会传递给每一个 `IApplicationContextAware` 的 `setApplicationContext` 方法. 可以在
`IApplicationContextAware`被调用到的时候, 获取一些额外的信息!

## 示例
    ClassScanner.getInstance(ScannerType.SERVER)
    .addParam(ScannerParamKey.SERVER_NODE_REDIS_INSTANCE_SUPPLIER, RedisGlobalUtil::getInstance)
    .scanner("com.game.server");