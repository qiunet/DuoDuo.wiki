# 游戏业务配置读取

    支持json文件（List格式），读取后可转成一对一或一对多的结构，使用@AutoWired注解填充即可根据引用使用读取的配置数据
    
    一对一：Map[ID, Cfg(配置数据的对象)]
    一对多：Map[ID, List[Cfg]]或Map[ID, Map[SubID(子ID), Cfg]]

    ID和SubId不限制数据类型，如Integer、Long、String等类型都可以，Cfg中的字段的数据结构支持基本数据类型和自定义数据类型，自定义数据类型需自定义转换类进行数据解析。


## Cfg

Cfg配置数据类使用`@Cfg`注解和继承对应结构的接口。Cfg中的配置字段可拥有Get方法，不能拥有Set方法 。  
结构接口：
* `ISimpleMapCfg`： Map[ID, Cfg]结构的数据
* `INestMapCfg`：   Map[ID, Map[SubID, Cfg]]结构的数据
* `INestListCfg`：  Map[ID, List[Cfg]]结构的数据  

Cfg中读取配置支持的数据结构：

* `基本类型及其包装类`  
* `Date`：仅支持yyyy-MM-dd HH:mm:ss格式，如2022-01-01 08:00:00  
* `LocalDateTime`：仅支持yyyy-MM-dd HH:mm:ss格式，如2022-01-01 08:00:00  
* `Enum`: 整数格式，以ordinal()值转换，也可继承IEnumReadable接口，自定义转换  值，若继承IEnumReadable接口时，则以value()值转换  
* `IntegerList`：Interger的List结构，与`List<Integer>`类似，字符串需用 ; 隔开  
* `IntegerSet`：Interger的Set结构，与`Set<Integer>`类似，字符串需用 ; 隔开  
* `LongList`：Long的List结构，与`List<Long>`类似，字符串需用 ; 隔开  
* `LongSet`：Long的Set结构，与`Set<Long>`类似，字符串需用 ; 隔开  
* `StringList`：String的List结构，与`List<String>`类似，字符串需用 ; 隔开  
* `StringSet`：String的Set结构，与`Set<String>`类似，字符串需用 ; 隔开  
* `Rewards`： 物品奖励类，格式：[{"id":ID, "value":数量},{"id":ID, "value":数量}]  
* `Consumes`： 物品消耗类，格式：[{"id":ID, "value":数量, "banReplace":是否禁止替换(0/1/true/false/yes/no) },{"id":ID, "value":数量}]

## 加载沙盒(ILoadSandbox)
为了避免加载中的错误配置数据污染了运行时配置数据. DuoDuo提供了沙盒功能, 允许在加载过程中进行初始化以及检查, 并且只要有异常抛出, 即终止加载配置替换到运行时配置!

## 其他接口
> `ICfgCustomInit`和`ICfgCheck`都是在沙盒环境里进行.`ICfgCustomInit`优先执行数据内部自定义的初始化, `ICfgCheck`负责最终的数据检查.   
> 两个接口都提供了`ILoadSandbox`, 所有获取数据和检查都只允许从`sandbox`获取!
 
* `ICfgCustomInit`：加载后置接口，用于在数据加载完成后可进行数据依赖修正
* `ICfgCheck`：配置检查接口，用于检测配置数据的正确性
* `ISortable`：排序接口，对Cfg的列表结构进行排序


## Convert
Cfg中的自定义数据类型需要自定义转换类Convert，根据类型选择继承Convert的基类，并重写`fromString(Field field, String str)`方法返回解析后的数据对象

* `BaseObjConvert`：Object子类的转换基类
* `BaseObjListConvert`：List<? extends Object>类型的转换基类
* `BaseObjSetConvert`：Set<? extends Object>类型的转换基类

#### 示例
```java
    public class Item {
        private int id;
        private int num;
    }

    public class ItemConvert extends BaseObjConvert<Item> {
        public Item fromString(Field field, String str) {
            String[] ar = str.split("x");
            Item item = new Item();
            item.id = Integer.parseInt(ar[0]);
            item.num = Integer.parseInt(ar[1]);
            return item;
        }
    }

    public class ItemListConvert extends BaseObjListConvert<List<Item>> {
        public List<Item> fromString(Field field, String str) {
            List<Item> list = new ArrayList();
            String[] ar = str.split("x");
            Item item = new Item();
            item.id = Integer.parseInt(ar[0]);
            item.num = Integer.parseInt(ar[1]);
            list.add(item);
            return list;
        }
    }

    public class ItemSetConvert extends BaseObjSetConvert<Set<Item>> {
        public Set<Item> fromString(Field field, String str) {
            String[] ar = str.split("x");
            Set<Item> set = new HashSet();
            Item item = new Item();
            item.id = Integer.parseInt(ar[0]);
            item.num = Integer.parseInt(ar[1]);
            set.add(item);
            return set;
        }
    }
```

## 完整示例

#### item.json
    [
        {
            "id":1,
            "level":1,
            "name":"物品1",
            "integers":"101;102;203",
            "date":"2022-01-01 08:00:00"
        },
        {
            "id":2,
            "level":10,
            "name":"物品2",
            "integers":"201;202;103",
            "date":"2022-02-01 08:00:00"
        }
    ]


#### Cfg Map[ID, Cfg] 结构
```java
    @Cfg("item.json")
    public class ItemCfg implements ISimpleMapCfg<Integer>, ICfgCheck, IAfterLoad {
        private int id;
	    private int level;
        private String name;
        private IntegerList integers;
        private Date date;
        private Item item;  // 自定义类

        @Override
        public void afterLoad() {
            // 加载配置数据后执行，加载配置的后置操作
        }

        @Override
        public void check() {
            // 加载配置数据后执行，对配置数据进行检测，在afterLoad之后
        }

        @Override
        public Integer getId() {
            return id;
        }

        public int getLevel() {
            return level;
        }

        public String getName() {
            return name;
        }

        public IntegerList getIntegers() {
            return integers;
        }

        public Date getDate() {
            return date;
        }
}
```

#### 自定义Item类
```java
    public class Item {
        private int id;
        private int num;
    }
```

#### 自定义Item类的Convert类
```java
    public class ItemConvert extends BaseObjConvert<Item> {
        public Item fromString(Field field, String str) {
            String[] ar = str.split("x");
            Item item = new Item();
            item.id = Integer.parseInt(ar[0]);
            item.num = Integer.parseInt(ar[1]);
            return item;
        }
    }
```

#### 使用 @AutoWired 填充到字段引用上
```java
    @AutoWired
	private ISimpleMapCfgWrapper<Integer, ItemCfg> itemMap;
	public ItemCfg getItemCfgById(int id) {
		return itemMap.getCfgById(id);
	}
```

## [DTools](https://github.com/qiunet/DTools)
[DTools](https://github.com/qiunet/DTools) 是集转换配置 AI编辑 各种小工具的一个软件. Excel按照一定的格式, 可以在里面转换出来我们需要的json.  

界面:
![界面](https://raw.githubusercontent.com/qiunet/DTools/main/img/ExcelToCfg.png)