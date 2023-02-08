# Server.conf

## server
Hocon 格式的[服务器自身配置](config), 配置当前服务的端口. 模式等. 需要放到classpath根目录,名字不能改变!   
使用时候为 `ServerConfig.instance.get(key)`即可!

### type (服务器类型)
目前定义了一些类型, 参阅ServerType. 如果不够, 可以提交PR或者Issue修改.

### server group (服务器组)
每个服务器组总用一个数据库. 一个组可以容纳**1 ~ 100**台服务器. 好处是可以根据组在线动态增减服务器. 不至于有的服务器压力巨大, 有的又非常闲.服务器组计数从1开始.

只有有**数据库**的服务才需要server group id, 玩法服就不需要了.

### id (服务器ID)
server.id规则:   
服务器组Id * 1000 + 组内自增ID * 10 + 类型ID  

比如: id: 1031 其中groupId为1 类型为LOGIC服(也称游戏服). 组内第三台服务器!  
比如: id: 32 类型为CROSS服(也称玩法服). 组内第三台服务器!  

### env_mode (环境类型)
参阅`ServerEnvMode`, 本地和线上以及测试有些处理不一样, 通过这个参数区别!

### 端口
* server_port 对外服务器的端口.
* node_port [服务间节点通讯](server_node)端口.
    

## redis
    redis 在DuoDuo的配置只需要在server.conf根目录下的redis下建一个对象.
 
    实例名: {
        timeout: 3000 , // 单位毫秒. 默认2000
        host: xxxx ,
        port: 6379 ,
        pass: "" , // 没有空字符串即可
    }
 
     对象包含 4个字段(host port timeout pass). 支持连接池的其它字段设置. 使用集成 BasePoolRedis 即可. 把ServerConfig实例 以及 Redis实例名传给父类.
    
    redis 下面可以创建多个redis实例配置!

## db
    db 目前仅支持mysql, 在server.conf 的db下面建立数据库对象.
    
    
    数据源名: {
        driverClassName: "com.mysql.cj.jdbc.Driver"
        url: "jdbc:mysql://localhost:3306/game?useUnicode=true&characterEncoding=utf-8&autoReconnect=true&serverTimezone=Asia/Shanghai"
        username: "qiunet"
        password: "******"
    }

    db 下面包含一个字段 entity_to_table_range 表示这个服务需要生成表的数据库(逗号隔开), 会自动按照数据库生成表到数据库.

    使用时候, 在数据库对象 Do 的注解@Table里面的dbSource标示数据源名, 标示这个Do使用的哪个数据源. 

    db下支持配置多个数据源! 

## 示例
    server: {
        // 是否正式版本. ServerEnvMode
        env_mode: LOCAL

        // 服务器和服务器通讯使用的Key 鉴权时候需要
        secret_key: EaLcfgAg3gBsv

        // 服务器的id 服务器的ID为 serverGroupId * 1000 + serverType * 100 + 组内自增ID
        // serverGroup 为自增 * 100 + 大区ID
        // serverType 1 为游戏服 2为跨服玩法服.  一个服务器组可以容纳100个服务器.
        id: 1101

        // 对客户端服务端口
        server_port: 8880

        // 服务节点间通讯端口.
        node_port: 8881
    }

    // db配置
    db: {
        // 生成表时候的范围. 必须是这个里面的源才会生成. 功能服和玩法服这里配置不一样 , 隔开
        entity_to_table_range: basic

        // basic源的db配置
        basic: {
            driverClassName: "com.mysql.cj.jdbc.Driver"
            url: "jdbc:mysql://localhost:3306/game?useUnicode=true&characterEncoding=utf-8&autoReconnect=true&serverTimezone=Asia/Shanghai"
            username: "qiunet"
            password: "********"
            // 可以扩展连接池字段参数
        }
    }
    // redis配置
    redis: {
        // data 示例的配置
        data: {
            host: localhost
            timeout: 3000
            port: 6379
            pass: ""
            // 可以扩展连接池字段参数
        }
    }


