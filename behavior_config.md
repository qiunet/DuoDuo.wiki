# 行为树配置导出

行为树配置包含两部分, **Condition** 配置和 **IBehaviorAction** 配置, 导出配置后, 可以有两个途径让DTools导入.   
* git raw地址
* 文件绝对地址

 ## 入口
 行为树配置入口是`CreateAiConfig.generator(path)`, 会自动导出Condition 和 IBehaviorAction 的配置.

 需要注意, 行为节点IBehaviorAction需要加入注解`@BehaviorAction`, 节点需要外面填值的参数字段需要加入注解`@BehaviorActionParam` 

 条件的字段需要加入`@ConditionField`, 以便生成文档的描述!

 ## 示意图:  
 ![示意图](https://raw.githubusercontent.com/qiunet/DTools/main/img/BehaviorTree1.png)
 ![示意图](https://raw.githubusercontent.com/qiunet/DTools/main/img/BehaviorTree2.png)
