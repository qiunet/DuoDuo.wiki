# 条件
&emsp;&emsp;支持真、非(not)的条件，同时支持多种（与and、或or、非not）条件组合。可以以配置的方式使用，这样程序只需要写好各种类型的条件逻辑，就可以通过配置来自由组合出各种组合的条件，使用非常方便，且灵活性高。

## 结构
条件分为3个部分: 
* `ICondition` 单个条件
* `IConditions` 条件集合组, 包含一组条件
* `IConditionType` 条件的类型枚举接口  
  
`IConditions`包含的各个`ICondition`是与(&&)的关系, 必须都满足才能算满足该条件! `IConditions`之间可以通过自身方法进行`not` `or` `and`的运算, 返回一个新的`IConditions`!


## 配置格式
### `1. 集合内节点都是与的关系`
	[{"type": "..."}, {"type": "..."}]
### `2.	集合与集合之间定义为或的关系`
	[{"type": "..."}, {"type": "..."}] || [{"type": "..."}]

#### 取反条件，加入 "not": "true" 结果取反
    [{"type": "...", "not":true, ...}]

#### 示例
    [{"type":"SEE_GOBLIN", "count":10}] //看见哥布林的数量达到10个


## ConditionType
&emsp;&emsp;定义好条件类型的枚举
#### 示例
```java
    public enum ConditionType implements IConditionType {
        SEE_GOBLIN("看到哥布林"),
        SEE_OMA("看见半兽人"),
        ;
        private final String desc;
        ConditionType(String desc) {
            this.desc = desc;
        }
        @Override
        public String desc() {
            return desc;
        }
    }
```

## Condition
&emsp;&emsp;条件具体处理类
#### 示例
```java
    public class SeeGoblinCondition implements ICondition<Hero, ConditionType> {

        @ConditionField(desc = "看见的数量")
        private int count;

        @Override
        public StatusResult verify(Hero hero) {
            return hero.isSee(Enemy.GOBLIN) ? StatusResult.SUCCESS : StatusResult.FAIL;
        }

        @Override
        public ConditionType getType() {
            return ConditionType.SEE_GOBLIN;
        }
    }
```