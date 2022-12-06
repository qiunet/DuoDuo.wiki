# ClassScanner

> 类的扫描, 会将classpath下面的类分门别类的整理好. 之后, 将自身作为参数, 传递给各个`IApplicationContextAware`处理. 作用相当于处理服务启动的所有准备工作.
>

## ClassScanner.getInstance()
    ClassScanner 为单例模式, getInstance时候.传入ScannerType数组.
    ClassScanner会根据传入的type扫描对应的 IApplicationContextAware

## 扫描类型 ScannerType 
    可以只处理有限的几个 IApplicationContextAware . 一般测试时候使用. 
    实际中, 使用ScannerType.SERVER 即可!

## IApplicationContextAware
    可以理解为一个启动处理的单元, 在这个里面处理一件事情. 每个这样的单元包含一个Type 和 一个order. order默认为0, 表示没有优先级.
    IApplicationContextAware会被ClassScanner调用, 被调用的方法为 
    `setApplicationContext(IApplicationContext context, ArgsContainer argsContainer)` 参数的前者为ClassScanner. 后者为外部传入的参数.

## 处理顺序
    order越大越靠前!

    如果有的 IApplicationContextAware 需要作为基础模块, 先加载出来. 需要实现并调大 order()方法返回值. 返回值默认为0. 

## 参数传入
    ClassScanner 可以通过 addParam 传入一组参数, 参数会传递给每一个 IApplicationContextAware 的 setApplicationContext 方法. 可以在
    IApplicationContextAware被调用到的时候, 获取一些额外的信息!