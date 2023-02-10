# 敏感词处理
在有玩家输入的地方,一般都需要有敏感词管理需求! 屏蔽词一般使用的算法是`DFA`算法匹配! DuoDuo的处理类是`BadWordManager`. 

## 敏感词库加载
1. 默认加载classpath下 `bad_word.txt`
2. LoadBadWordFileEvent 事件触发指定的文件加载
3. LoadBadWordEvent 事件触发指定的数据加载

## 处理方式
* **发现**

发现玩家输入有敏感词, 返回触发的屏蔽词给业务. 业务根据需求决定是否要展示出去! 

------ 
> 1. BadWordFilter.instance.powerFind(输入)  
>> 去除非中文干扰字符后执行find方法. 能处理 `毛~泽3s东`这种!
-----
> 2. BadWordFilter.instance.find(输入) 
>> 仅仅查找屏蔽词 能处理`毛泽东`这种
------
* **替换**
------ 
> 1. BadWordFilter.instance.powerFilter(输入, 替换字符串)  
>> 去除非中文干扰字符后执行find方法. 能处理 `毛~泽3s东`这种!
-----
> 2. BadWordFilter.instance.doFilter(输入, 替换字符) 
>> 仅仅查找屏蔽词 能处理`毛泽东`这种
------

将屏蔽词替换成 `**` 字符

## 示例
    DefaultBadWord defaultBadWord = new DefaultBadWord(new String[]{"柟", "王岐山", "王玉刚", "毛泽东", "fuck", "www.qq.com"});
    LoadBadWordEvent.valueOf(defaultBadWord).fireEventHandler();

    Assertions.assertEquals("毛泽东", BadWordFilter.instance.powerFind("sss毛2泽3东7--"))
    
    Assertions.assertEquals("王岐山", BadWordFilter.instance.find("s王ss王岐山7--"));

    Assertions.assertEquals("ss王s****7我****--", BadWordFilter.instance.powerFilter("ss王s王s#岐&&山7我毛~泽~东--"));
