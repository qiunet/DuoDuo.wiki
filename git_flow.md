# Git 开发流程
## 分支管理 
* `master`   master是可以打包的develop分支. 只`merge` `develop`的分支代码
* `develop`  所有的人都从develop切branch开发, 最终合并也是到这个分支
* `stables`  目录, 所有封板后的分支放这里.
* `officials` 目录, 所有上线的分支放这里. 
* `个人目录`   比如: `qiunet/develop` 每个人自己的`feature` `develop`都放自己的目录  

其中, `master`和`develop`需要有分支保护, 只能由主管来进行`merge` 和 `push`! 这样, 整体是一个清晰简洁的分支管理!

## 分支流程
> `stables` 和 `officials` 只修复bug , 不再在上面开发新内容! bug修复后, 记得同步到 `develop`!

###  新增开发者
假定开发者为`hjp`, 从`develop`切出新分支, 命名为:`hjp/develop`. 之后, 这个人的所有的开发都是基于`hjp`前缀命名!

### 新开发功能
* 小功能, 直接在个人目录的`develop`开发.
* 较大的功能, 需要基于当前个人目录的`develop`分支, 切出新的分支, 命名: 
  `hjp/feature_功能名`!
  
  #### 确定非当前版本  
  1. 基于现有版本，在现有版本打分支进行开发，再合并会公共`master`
  2. 基于之后版本，自己在自己目录下新建分支开发

### 开发完毕
1. 自己先将`个人目录/feature_功能名`  合并到`个人目录/develop`
2. 将 `develop` `rebase` 到 `个人目录/develop`
3. 请求主管将个人目录的`develop`合并到`develop`
4. 如果需要发布开发服, 主管需要将`develop`合并到`master`
5. 操作`jenkins`发布

###  封板
> 封板后, 需要将`master`分支切一个到`stables`, 命名为: `stables/版本号_yyMMdd`, 其中`yyMMdd`为日期格式!

### 线上发布
> 上线基于当前已经测试的`stable`分支, 切出分支到`officials`下, 命名规则与`stables`下一致!
