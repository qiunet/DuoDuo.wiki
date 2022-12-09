# 事件观察者
&emsp;&emsp;Event listener有个局限, 没法对一个对象进行粒度细化的事件增删. 所以就有了`ObserverSupport`, `ObserverSupport`可以对某个MessageHandler以对象为粒度进行某个事件的attach remove等操作! 
> 注意, `IObserver`的添加是运行时添加和移除, 跟event listener有区别!

## IObserver
&emsp;&emsp; 观察者接口, 所有观察者需要实现该接口. 然后attach到`ObserverSupport`, 接口或者类结构自定义, 最终也是fire地方根据class, 提供Consume来调用定义的方法!

## IObserverSupportOwner
&emsp;&emsp; 定义`ObserverSupport`的接口, 然后返回本身, 可以给任何持有`ObserverSupport` 的类实现. 实现后, 该类拥有等同于`ObserverSupport`的API.  
API分3类:  
  * attach once 将观察者attach到`ObserverSupport`, 返回`Observer`对象
  * remove 清理指定的`Observer`
  * fireObserver 触发观察者处理, 分为异步和同步触发.

## Observer
&emsp;&emsp; 调用attach后返回的数据. 可以通过持有的该对象, 移除观察. 

## ObserverSupport
&emsp;&emsp; 观察者的支持类, API类似 `IObserverSupportOwner`.  一般被有被观察需要的对象持有. 该对象最好实现 `IObserverSupportOwner`!

## 示例
定义接口:  
    
    public interface ITest extends IObserver {
            void fire();
    }

定义Support  

    CommMessageHandler handler = new CommMessageHandler();
    ObserverSupport<CommMessageHandler> observerSupport = new ObserverSupport<>(handler);

    AtomicInteger counter = new AtomicInteger();
    // attach a observer
    Observer<ITest> observer = observerSupport.attach(ITest.class, () -> {
        counter.incrementAndGet();
    });

    // fire observer
    observerSupport.syncFire(ITest.class, ITest::fire);
    
    // remove observer
    observer.remove();

