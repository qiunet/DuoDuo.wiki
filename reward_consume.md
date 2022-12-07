# 奖励消耗格式
## 奖励（Rewards）
#### 配置格式
    [{"id":物品ID, "value":物品数量}, {"id":物品ID, "value":物品数量}, ...]
#### 示例
    [{"id":101,"value":10}, {"id":201,"value":5}]  

#### BaseReward
&emsp;&emsp;不同类型的物品（货币/道具/装备等）定义不同的Reward类，继承BaseReward，各自处理奖励检验（doVerify）及发放奖励（grant）

#### RewardContext
&emsp;&emsp;Rewards的上下文，记录了奖励主体、校验结果、真实奖励等；校验奖励和发放奖励时需要在奖励主体的线程下执行



## 消耗（Consumes）
#### 配置格式
    [{"id":物品ID, "value":物品数量, "banReplace":是否禁止替换(0/1/true/false/yes/no)，可选 }, {"id":物品ID, "value":物品数量}, ...]
#### 示例
    [{"id":101,"value":10,"banReplace":true}, {"id":201,"value":5}]

#### BaseConsume
&emsp;&emsp;不同类型的物品（货币/道具/装备等）定义不同的Consume类，继承BaseConsume，各自处理消耗检验（doVerify）及真实消耗（doConsume）

#### ConsumeContext
&emsp;&emsp;Consumes的上下文，记录了消耗主体、校验结果等；校验消耗和真实消耗时需要在消耗主体的线程下执行