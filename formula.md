# 数学公式
DuoDuo 能提供策划使用的数学公式分解以及计算, 一般使用场景为游戏的技能! 比如:   
`[3, 10] * (self.maxHp() / 100)`  
即从[3, 10] 随机一个数值 * (自己最大血量 / 100), 策划可以很方便的根据业务情况进行数值的设定!

## 支持类型

* 加(+) 减(-) 乘(*) 除(/)
* 括号 ()
* 随机数 示例:`[start, end]`,前开后闭区间 值可以是表达式
* 绝对数值 
* 参与计算双方属性 己方: self  对方: target
* log 示例: `log(表达式)`
* sqrt 示例: `sqrt(表达式)`

## 示例
    String str = "4 * (5 + log(5 + 15.0855))";
    // String str = "[(3 + 6), (5 + 20)]";
    IFormula parse = FormulaParseManager.parse(str);
	double cal = parse.cal();