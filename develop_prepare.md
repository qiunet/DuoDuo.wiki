# 开发准备

## 工具准备
1. 需要准备`Mysql`和`Redis`
2. 开发工具根据自己喜好. 支持maven即可
3. 在pom.xml里面导入`duoduo-all`

```
<dependency>
    <groupId>io.github.qiunet</groupId>
    <artifactId>duoduo-all</artifactId>
    <version>${version}</version>
</dependency>
```
4. 定义启动需要[配置](server_conf)server.conf

> server.conf 包含DuoDuo启动需要的大部分配置, 是必须的. 详细请查看server.conf[详细配置说明](server_conf)

5. 定义启动类


## server.conf

