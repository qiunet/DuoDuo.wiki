# 开发准备

## 工具准备
1. 需要准备`Mysql`和`Redis`
2. 开发工具根据自己喜好. 支持maven即可
3. 在pom.xml里面导入`duoduo-all`
4. 视情况, 导入[`ProjectInit`](project_init)和[`GameTest`](stress_testing).

```
<dependency>
    <groupId>io.github.qiunet</groupId>
    <artifactId>duoduo-all</artifactId>
    <version>${version}</version>
</dependency>
```
4. 定义启动需要配置[server.conf](server_conf)

> server.conf 包含DuoDuo启动需要的大部分配置, 是必须的, 放在classpath根目录. 详细请查看server.conf[详细配置说明](server_conf)

5. 定义[启动类](bootstrap)(Main 入口)
   > 以下为简单描述. 具体请参考[服务启动](bootstrap).在工程的main方法里面加入如下逻辑.
   1. 添加扫描
   > ClassScanner.getInstance(ScannerType.SERVER)
   .addParam(ScannerParamKeySERVER_NODE_REDIS_INSTANCE_SUPPLIER,       RedisGlobalUtil::getInstance)
   // 最后的scanner的包名参数应该根据你的项目来决定  
   .scanner("com.game.server");  
   2. 定义Hook
   > 实现Hook的一个实例, 如果不想弄, 有DefaultHook. 基本能用!

   3. 启动
   > BootstrapServer.createBootstrap(hook)  
    .listener(bootstrap config)  // 第一个监听的服务  
    .listener(bootstrap config)  // 第二个监听的服务  
    .await();

6. [打包部署](deploy_package)

