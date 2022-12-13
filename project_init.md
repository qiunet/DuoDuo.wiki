# 基础代码生成
&emsp;&emsp;`Do`是DataBase Object, 和数据库的表字段一一对应.  `Bo`是Business Object. 属于在Do上封装一层后给业务使用.   
&emsp;&emsp;以往和数据库以及Redis的交互, 以前常常会漏掉一些字段, 导致比较严重的bug. 所以在`DuoDuo`希望可以一处配置, 然后代码生成来解决一致性问题.
所有的数据结构分为EntityList 和 Entity. 里面再区分 Cache. Db 和 Redis 三种数据源.  
&emsp;&emsp;`DuoDuo`定义采用有xsd来约束的xml格式.然后另起一个main类, 调用DuoDuo的`ProjectInit`分析, 最终通过`velocity`模板来生成!

需要引入jar:  

    <dependency>
        <groupId>io.github.qiunet</groupId>
        <artifactId>ProjectInit</artifactId>
        <version>${duoduo.version}</version>
    </dependency>


### 结构类型
* `IEntity`
  > 定义返回主键值`key()`的方法!  
  通常用于一个主键对应一个对象的数据实体, 比如Player数据, key为玩家ID.
* `IEntityList`
  > 继承了`IEntity`, 返回第二主键`subKey()`!  
  通常用于一对多的数据实体! 比如玩家背包数据, key 为玩家ID, subKey 为物品ID.

### 数据源类型
* db 直接操作db
  > 在db基础上优化增加一种方式, 先从db加载, 缓存在玩家身上, 玩家下线后清空数据. 缓存的生命周期跟玩家对象一致!
* cache 缓存数据在本地
* redis 缓存数据在redis

## xml定义
首先列出xml的字段含义:  

|字段|含义|默认值| 备注|
|----|----|----| ---|
| key |主键|  无 | |
| subKey | 第二主键|无| list 结构才有|
| name| Do名| 无||
|redis| redis util完整路径| 无| redis源才有|
| dbSource| 数据源(server.conf配置)| 无||
| splitTable|是否分表|false| 需要分表必填|
| baseDir|基础路径| src/main/java |基于根目录|
| comment|类注释| null ||
| packageName | 生成到的包路径| 无||
|loadAllData|把所有数据加载进缓存|false|list 结构且数据缓存的才有|


如果需要最好是 **copy** 过去修改. 示例如下:  
|结构类型|数据源类型|示例地址|
|----|-----|----|
|IEntity|db|[示例地址](https://github.com/qiunet/DuoDuo/blob/master/ProjectInit/src/test/resources/xml/player.xml)|
|IEntityList|db|[示例地址](https://github.com/qiunet/DuoDuo/blob/master/ProjectInit/src/test/resources/xml/item.xml)|
|IEntity|cache|[示例地址](https://github.com/qiunet/DuoDuo/blob/master/ProjectInit/src/test/resources/xml/guild.xml)|
|IEntityList|cache|[示例地址](https://github.com/qiunet/DuoDuo/blob/master/ProjectInit/src/test/resources/xml/guild_member.xml)|
|IEntity|redis|[示例地址](https://github.com/qiunet/DuoDuo/blob/master/ProjectInit/src/test/resources/xml/vip.xml)|
|IEntityList|redis|[示例地址](https://github.com/qiunet/DuoDuo/blob/master/ProjectInit/src/test/resources/xml/equip.xml)|

### field定义
|字段名|含义| 选项|
|---|----| ---|
|name| 字段名|无|
|type| 字段类型, 仅可选择提供的选项| int long String|
|jdbcType| jdbc类型,仅String类型需要|VARCHAR190,VARCHAR255, VARCHAR1000...|
|defaultVal| 默认值|

***注意:***
> 字段的名不可以修改, 不可删除.   
>  字段的类型只能往上升级. 比如int -> long VARCHAR190 -> VARCHAR255

### constructor
可以给Do提供多个构造函数, 但是默认会生成一个空的构造函数! 代码如下:

    // 可以多个构造
    <constructor>
		<constructor_arg field="uid"/>
	</constructor>

## 生成Main类
生成调用的是 `ProjectInitCreator.create("路径");`, 路径为classpath下的相对路径. 