# UDP路由穿透
## NAT(Network Address Translation)
&emsp;&emsp;在Internet中, 每个设备需要一个IP, 有了IP, 才能进行端到端的通讯.  过往IP一般指`IPv4` (现在有下一代`IPv6`, 但是没有普及, 很多时候仍然是使用IPv4), 由4个字节32位表示, 表示范围段从 `0.0.0.0` 到 `255.255.255.255`! 也就是说中只有`4,294,967,296`个地址。其中还有一些地址是为特殊用途所保留的，如专用网络（约1800万个地址）和多播地址（约2.7亿个地址）.  
&emsp;&emsp;随着现在家庭需要联网设备的增加,  IP地址已经面临枯竭! 无法为每个设备分配一个`IPv4`地址! NAT技术应运而生. 在家庭中, 只有一个路由器具备公网IP, 其它设备都属于内网设备. 共用一个公网IP, 路由器给设备分配的IP则为内网IP. 例如: `192.168.1.100`.
![网络示意图](img/network.jpg)  
&emsp;&emsp;`NAT`就是解决IP资源枯竭的问题! `NAT`是路由器可以在内网与外网交互过程中, 修改数据中的IP以及端口的一种技术! 例如: 手机访问某个网站, 网站获得的就是路由器的公网IP和对外端口, 路由器保留端口 -> 内网IP和端口的映射关系!

## 通讯模型
&emsp;&emsp;现在假定有一个Server, Client1 和 Client 2分别通过各自Router连接到Server的 12345 端口. Client 和 Server之间可以双通道发送消息,  则模型如下! 
![通讯示意图](img/communication.jpg)
### Client1 向Server发送消息, 会有如下步骤:
1. 发起请求, 本地随机空闲端口: `192.168.1.100:42354 -> 8.8.8.8:12345`
2. 经过路由变成: `3.3.3.3:50553 -> 8.8.8.8:12345` 并生成映射表
3. 消息到达服务器 服务器回消息: `8.8.8.8:12345 -> 3.3.3.3:50553`
4. 消息到达路由, 路由查询表将消息转为: `8.8.8.8:12345 -> 192.168.1.100:42354`
> **Client2 请求也是类似流程, 只是端口不一样!**

## 如何穿透
&emsp;&emsp;如果Client1 想向Client2 发送某条消息, 传统做法是Server转发, 如果频率不高或者重要消息, 这么做是没有问题的. 但是如果是高频不重要的消息, 则会给Server带来过高的CPU和带宽负载!  
&emsp;&emsp;有没有一种可能让Client1 直接和 Client2 交互呢? 网上搜了下, 还真有, 学名叫: 路由穿透, 应用场景大概是视频通话等,   Server 下发两个客户端的公网IP和端口, 然后客户端和客户端就跳过Server直接通讯. Server 仅需要维护所有客户端的公网IP和公网Port列表, 以及一部分重要的协议通讯! 如下图:  
![示意图](img/router_penetration.png)
### 注意点
&emsp;&emsp;一部分路由器的 NAT 检查比较宽松。一旦 NAT 表项建立，只要路由器上收到的报文，目的 IP 和目的端口号能够匹配到 NAT 表项，都会转发到表项对应的内网设备。   
&emsp;&emsp;另一部分路由器的 NAT 检查比较严格，只有内网设备向指定的目的 IP、目的端口号发送过数据，来自这个 IP 和端口号的报文，才能转发到内网设备。 所以这种需要先向对方发一个包, 在路由器留下对方的IP和Port. 

## 代码
### 服务端
```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.SocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.DatagramChannel;
import java.nio.charset.StandardCharsets;
import java.util.*;
/***
 *
 * @author qiunet
 */
public class NatServer {
    private static final Map<SocketAddress, String> ADDRESSES = new HashMap<>();
    public static void main(String[] args) {
        try(DatagramChannel channel = DatagramChannel.open()) {
            channel.bind(new InetSocketAddress( 12345));
            ByteBuffer buffer = ByteBuffer.allocate(256);
            while (true) {
                try {
                    buffer.clear();
                    SocketAddress address = channel.receive(buffer);
                    buffer.flip();

                    String msg = StandardCharsets.UTF_8.decode(buffer).toString();
                    System.out.println("Server Received "+address.toString()+" Msg: "+msg);
                    handlerNewAddress(channel, address);
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    /**
     * 处理新地址
     * @param channel channel
     * @param address 地址
     * @throws IOException
     */
    private static void handlerNewAddress(DatagramChannel channel, SocketAddress address) throws IOException {
        if ( ADDRESSES.containsKey(address)) {
            return;
        }
        String newAddress = ((InetSocketAddress) address).getHostString() +  "_" + ((InetSocketAddress) address).getPort();
        channel.send(StandardCharsets.UTF_8.encode(concatAddress()), address);
        ADDRESSES.keySet().forEach(address1 -> {
            try {
                channel.send(StandardCharsets.UTF_8.encode(newAddress), address1);
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
        ADDRESSES.put(address, newAddress);
    }

    /**
     * 不打算使用json  protobuf了. .直接拼字符串. 自己解析
     * @return
     */
    private static String concatAddress() {
        if (ADDRESSES.isEmpty()) {
            return "Null";
        }
        StringJoiner joiner = new StringJoiner(" ");
        ADDRESSES.values().forEach(joiner::add);
        return joiner.toString();
    }
}
```
### 客户端
```java

import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.SocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.DatagramChannel;
import java.nio.charset.StandardCharsets;
import java.util.HashSet;
import java.util.Set;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

/***
 *
 * @author qiunet
 */
public class NatClient {
    private static final ScheduledExecutorService executorService = Executors.newScheduledThreadPool(8);
    private static final SocketAddress SERVER_ADDRESS = new InetSocketAddress("Server Host", 12345);
    private static final Set<SocketAddress> ADDRESSES = new HashSet<>();

    public static void main(String[] args) throws IOException {
        AtomicInteger counter = new AtomicInteger();
        try (DatagramChannel channel = DatagramChannel.open()){
            channel.send(StandardCharsets.UTF_8.encode("Hello Server!"), SERVER_ADDRESS);

            executorService.scheduleAtFixedRate(() -> {
                broadcast(channel, "第"+counter.incrementAndGet()+"次广播消息!");
            }, 2, 20, TimeUnit.SECONDS);

            ByteBuffer buffer = ByteBuffer.allocate(512);
            while (true) {
                buffer.clear();
                try {
                    SocketAddress address = channel.receive(buffer);
                    buffer.flip();

                    String msg = StandardCharsets.UTF_8.decode(buffer).toString();
                    System.out.println("<<< Client Received "+address.toString()+" Msg: "+msg);

                    if (address.equals(SERVER_ADDRESS)) {
                        handlerNewClient(channel, msg);
                    }
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
    }

    /**
     * 处理来自服务器的udp客户端新增消息
     * @param channel channel;
     * @param msg 服务器的消息
     */
    private static void handlerNewClient(DatagramChannel channel, String msg) throws IOException {
        if (msg.equals("Null")) {
            return;
        }

        String[] strings = msg.split(" ");
        for (String string : strings) {
            String[] split = string.split("_");
            InetSocketAddress address = new InetSocketAddress(split[0], Integer.parseInt(split[1]));
            if (ADDRESSES.add(address)) {
                channel.send(StandardCharsets.UTF_8.encode("Connect Request!"), address);
            }
        }
    }

    /**
     * 广播消息
     * @param msg 消息内容
     */
    private static void broadcast(DatagramChannel channel, String msg) {
        ADDRESSES.forEach(address -> {
            try {
                channel.send(StandardCharsets.UTF_8.encode(msg), address);
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    }
}
```

## 测试
需要找一台机器, 作为Server, 部署Server的代码!  
两台非同一内网机器, 作为Client, 编译执行Client的代码!