# protobuf 是如何存储数据

## varint
`varint` 是protobuf表示数字的一种方式, 在表示较小的数字方面会比较节省流量!  
原理是每个字节, 都会使用高位的1bit来表示后面是否还有数据. 如果有数据, 是采用,去掉高位bit, 然后倒装的方式拼出原始数字!   
### 例如:  
`1`的表示为: `0000 0001`  
`150`的表示为: `10010110 00000001` 第一个字节的第一bit表示后面还有数据, 数字最终是按照 `00000001 00010110`拼装!

## 类型
|ID	| `Protobuf`存储类型	|数据定义类型|
| ----|---|---|
|0	|VARINT	|`int32`, `int64`, `uint32`, `uint64`, `sint32`, `sint64`, `bool`, `enum`|
|1	|I64	|`fixed64`, `sfixed64`, `double`|
|2	|LEN	|`string`, `bytes`, `embedded messages`, `packed repeated fields`|
|5	|I32	|`fixed32`, `sfixed32`, `float`|


## 组织形式
`protobuf`采用的3段组合, 即`TLV`(`tag-length-value`), 没有length则省略!  

* tag 采用 `field_number << 3 | 类型ID`
  > 例如:   
  `field_number = 1, type = int32`  最终的tag为 `1 << 3 | 0 = 8`
  `field_number = 2, type = string`  最终的tag为 `2 << 3 | 2 = 18`
* length 
  > 如果tag 中`类型ID == 2`, 则需要 `读取/写入` 一个长度! 其它`类型ID`省略
* value
  > 根据 tag 中`类型ID`, `encode/decode` 值

## 示例: 
用两个示例来解释, 最终字节数据是怎么计算的:  

### 示例一  
```
message Test1 {
  string val = 2;
}
```

`val`值为`testing`, 其最终字节数据为:  
> `18 07 [116, 101, 115, 116, 105, 110, 103]`  

在这个Message, field_number = 2, string 对应ID = 2, 则`tag`为 `2 << 3 | 2` 为`00010 010 = 18`   
`string` 为`LEN`类型, 需要写入长度, 为 7. 后面`[116, 101, 115, 116, 105, 110, 103]`为`testing`的字节数据!

### 示例二
````
message Test2 {
    Test1 test = 1;
    int32 num = 2;
}
````
`test`为上面的例子, `num`为5, 其最终的字节数据为:   
> `10, 9, [18, 7, 116, 101, 115, 116, 105, 110, 103], 16, 5`

在这个message中, test的`field_number`为`1`, 类型为message, 数据`ID=2`的类型.
其tag计算为: `1 << 3 | 2 = 10`, 因为描述类型为message, 需要写入`LEN = 9`, 之后中括号里面的数据就是`示例一`的数据!   
`num`的`field_num = 2`, `int32`属于`ID=1`的类型, 其tag计算为: `2 << 3 | 0 = 16` VARINT没有需要length, 直接读取值为 `5`!

## 其它
1. 因为一个byte只有`7bit`用来表示真实数字, 如果存储数字比较大, 则不会省流! 存储负数因为有符号数字的表示方式问题, 甚至数据长度更大!
2. 如果存储string, 存储字节数差不多! 所以protobuf除了方便, 和自定义字节流协议数据量差不多!
3. protobuf 和 json序列化速度差不多, 但是反序列化的速度快5倍的样子!
  `````
   * Benchmark                                     Mode  Cnt        Score        Error  Units
 * TestJsonAndProtobuf.testJsonSerialize        thrpt    3  2845000.715 ± 287498.223  ops/s
 * TestJsonAndProtobuf.testProtobufSerialize    thrpt    3  2423221.545 ± 252700.364  ops/s
 *
 * TestJsonAndProtobuf.testJsonDeserialize      thrpt    3  1989813.290 ± 580257.673  ops/s
 * TestJsonAndProtobuf.testProtobufDeserialize  thrpt    3  9700656.278 ± 782471.226  ops/s
  `````

  ## 参考
  [1] [https://protobuf.dev/programming-guides/encoding/](https://protobuf.dev/programming-guides/encoding/) google protobuf encoder  

  
  [2] [https://en.wikipedia.org/wiki/Type-length-value](https://en.wikipedia.org/wiki/Type-length-value) wiki TLV