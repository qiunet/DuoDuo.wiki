# 协议生成
协议生成会自动扫描`@ChannelData`注解, 读取分析并生成protobuf的proto文件.

## 入口
协议生成需要重新定义main入口, 入口类为`GeneratorProtoFile`.   
需要先调用ScannerClass. 传入`ScannerType.GENERATOR_PROTO`  
如果输出路径需要读取文件, 还需要加入`ScannerType.FILE_CONFIG`  

## 参数
* 类型 (ProtoGeneratorModel)
  - GROUP_BY_MODULE 按照模块分文件
     > 该模式需要在协议package下的package-info.java 加入注解`@ProtoModule("模块名")`
  - ONE_PROTOCOL_ONE_FILE 一个协议一个文件
  - ALL_IN_ONE 所有协议放一个文件里面

* protobuf 版本(ProtobufVersion)
   - V2 服务端使用的V3.兼容生成V2的字节数据
     > V2 主要是加入了`optional` 关键字. 默认所有的都是`optional`   

   - V3 按照protobuf3生成
  
* 部分特性 (GeneratorProtoFeature)
  -  DEFAULT_PROTO_PACKAGE 修改默认的proto package. 默认值 proto
  -  OUTPUT_PROTOCOL_LIST_ENUM 生成一个所有协议的 枚举
  -  ENUM_TO_INT 枚举 转成 int值.
  -  OUTPUT_PROTOCOL_MAPPING_MD 生成协议的映射markdown文件(可以放到git上供客户端查看)
  -  COMPATIBLE_CHECK 检查当前生成版本和当前已有版本的兼容性

## 示例
    GeneratorProtoFile.generator(
        File(svnDir), ProtoGeneratorModel.GROUP_BY_MODULE, ProtobufVersion.V2,
        GeneratorProtoFeature.DEFAULT_PROTO_PACKAGE,
        GeneratorProtoFeature.COMPATIBLE_CHECK,
        GeneratorProtoFeature.ENUM_TO_INT
    )