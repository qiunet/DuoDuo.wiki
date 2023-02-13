# 业务部署打包
&emsp;&emsp;打包的工具有多种, maven本身也支持打成其它形式的包. 但是如果有定制要求的话, 我们选择就窄了不少, 我们选择使用 `Assembly`!

## 步骤
1. 将模块中配置文件剔除, 并打成`jar`
2. 将常规依赖放到指定文件夹 `common-lib`
3. 将项目模块依赖放到另一个指定文件夹 `lib`
4. 将启动以及其它脚本放到 `bin`
5. 将配置`config` 和 `server.conf` 等放到 `conf` 
6. 按照该目录结构将所有文件打包成**压缩文件** 

## Assembly
示例:

```
<assembly xmlns="http://maven.apache.org/ASSEMBLY/2.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://maven.apache.org/ASSEMBLY/2.0.0 http://maven.apache.org/xsd/assembly-2.0.0.xsd">
    <id>1.0.0.release</id>
    <formats>
        <format>zip</format>
    </formats>
    <includeBaseDirectory>false</includeBaseDirectory>
    <dependencySets>
        <dependencySet>
            <useProjectArtifact>true</useProjectArtifact>
            <outputDirectory>lib</outputDirectory>
            <!--指定只打包多多的jar, 如果注释,则将所有lib打包-->
            <includes>
                <include>com.xy.game.server:*</include>
                <include>io.github.qiunet:*</include>
            </includes>
        </dependencySet>
        <dependencySet>
            <useProjectArtifact>true</useProjectArtifact>
            <outputDirectory>common-lib</outputDirectory>
            <!--指定只打包多多的jar, 如果注释,则将所有lib打包-->
            <excludes>
                <exclude>com.xy.game.server:*</exclude>
                <exclude>io.github.qiunet:*</exclude>
            </excludes>
        </dependencySet>
    </dependencySets>
    <fileSets>
        <fileSet>
            <directory>${project.build.outputDirectory}</directory>
            <includes>
                <include>config/**</include>
                <include>*.xml</include>
                <include>*.conf</include>
                <include>*.txt</include>
                <include>*.properties</include>
            </includes>
            <excludes>
                <exclude>logback-test.xml</exclude>
                <exclude>server.conf</exclude>
            </excludes>
            <outputDirectory>conf</outputDirectory>
        </fileSet>
        <fileSet>
            <directory>${project.basedir}/assembly/shell/</directory>
            <outputDirectory>bin</outputDirectory>
            <fileMode>0755</fileMode>
        </fileSet>
    </fileSets>
</assembly>
```