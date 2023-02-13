# 业务配置文件
&emsp;&emsp;业务的运行, 有许多服务本身需要的数据配置. 大部分采用`hocon`或者`properties`! `properties`作为老牌配置使用的文件格式, 其缺点也非常明显. 不能中文注释, key的命名没有层次感等. 而这些在hocon中都得到了改善, 所以`DuoDuo`虽然也支持`properties`, 但是推荐使用`hocon`.

## 注解
* DConfig  
&emsp;&emsp;注释到一个单例类上面, `value`是classpath相对路径以及文件名. 表示是一个配置.
* DConfigInstance  
&emsp;&emsp;可以注释给字段, `value`是classpath相对路径以及文件名. 给一个静态字段添加注释后, DuoDuo会自动将该Config的实例注入到对应的字段中.
* DConfigValue
&emsp;&emsp;针对字段的, 如果类有`DConfig`注解, 这里`value`填写配置文件的key即可, 否则需要加入`configName`字段描述!


## 简单示例
也可以去看看DuoDuo中的`ServerConfig`


    @DConfig(value = ServerConfig.CONFIG_FILE_NAME)
    public enum ServerConfig {
        instance;
        // 部分的配置字段名. 外部需要. 所以需要定义.
        public static final String CONFIG_FILE_NAME = "server.conf";
        
        @DConfigInstance(CONFIG_FILE_NAME)
        private static DHocon config;

        public static ServerConfig getInstance() {
            return instance;
        }

        @DConfigValue(value = "server.id", defaultVal = "0")
        private static int serverId;

        public static int getServerId() {
            return serverId;
        }
        
        public static DHocon getConfig() {
		    return config;
	    }
    }
