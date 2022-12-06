# Bo Do自动生成

## 为什么要做自动生成
    和数据库以及Redis的交互, 以前常常会漏掉一些字段, 导致比较严重的bug. 所以在DuoDuo希望可以一个地方配置, 所有地方一致来保证不出现问题.
    所有的数据结构分为EntityList 和 Entity. 里面再区分 Cache. Db 和 Redis 三种数据源.


## 列表类型 EntityList

## 单结构类型 Entity