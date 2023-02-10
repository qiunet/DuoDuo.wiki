# [DTools](https://github.com/qiunet/DTools)
&emsp;&emsp;与DuoDuo搭配的开发工具, 具备Excel配置数据转换json, 行为树编辑器, 账号登录, 协议联调, GM命令发送, 以及各种方便服务端开发的小工具(比如: json查看  正则表达式等)!

`DTools 登录流程是按照现有业务来做的, 需要改登录那块的流程才能适配其它项目!`


## 配置
DuoDuo采用的Excel来配置, 需要有固定的文件头和严格的命名规则! 文件名为: `中文描述_英文描述.xlsx`. 最终生成的文件为: `英文描述_sheet名.json`
![Excel转配置Json](img/ExcelToCfg.png)
### excel格式

| 行数  | 内容     | 示例                                    |
|-----|--------|---------------------------------------|
| 1   | 中文描述   | 随意.给策划看                               |
| 2   | 代码中变量名 | id val...                             |
| 3   | 类型     | int / long / string / int[] / long[]  |
| 4   | 输出范围   | ALL / CLIENT / SERVER / IGNORE(忽略输出列) |



>  如果第二行变量名为 ".ignore". 并且某一行数据中该列的值标注为 true  yes 1 等值. 这行数据忽略.


### sheet 规则
1. sheet 如果为end . 后面的内容就不会读取.
2. sheet 如果开头为 # 该sheet忽略.不读取
3. sheet 名包含 `c.` 表示仅客户端需要. `s.` 表示仅服务器需要
4. sheet 名包含其它比如`lua.` 表示客户端需要按照lua输出. 会去 home目录下的`.dTools/ejs` 找对应的ejs模板


## 工具
![工具集合](img/Tools.png)

## 行为树编辑
![行为树编辑](img/BehaviorTree1.png)
![行为树菜单](img/BehaviorTree2.png)

## 其它界面
![批量登录](img/GameLogin1.png)
![协议联调](img/GameLogin2.png)
![GM命令](img/GmCommand.png)

