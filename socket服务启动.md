一、mvn install打包项目，导入依赖

```
         <dependency>
            <artifactId>nafos</artifactId>
            <groupId>hxy</groupId>
            <version>1.3.0-release</version>
        </dependency>
```

二、启动main方法开启服务

```
@ComponentScan(value = ["com", "nafos"])
class SocketRun

fun main() {
    /**
     * server可传SocketConfiguration参数  不传默认端口号9090
     */
    socketServer().start(SocketRun::class.java)
}

/**
 * server包中的socket连接同时支持websocket和tcpsocket的JSON协议
 * 但是不支持CRC32校验和zip压缩信息
 * 也不支持protobuffer消息传递。
 * 如果需要以上两条的支持，请导入 protocol模块，查看对应API
 */
@Controller
class TestSocketController {

    /**
     * @desc 接收路由为500的socket请求，三个参数为毕传，其中channel可在 initchannel() 方法后替换成高级的client
     *       客户端发送的协议格式为  [clientCode]|[serverCode]|[body的Json字符串]
     * @param channel  与客户端保持的channel通道
     * @param map      接收的JSON参数，也可以直接使用bean类接收，会自动转换
     * @param clientCode  客户端带过来的需要回传路由信息，用以给客户端精准反馈
     */
    @Handle(code = 500)
    fun login(channel: Channel, map: Map<String, String>, clientCode: Int) {
        println(map)
        val token = "唯一字符串"
        //将此链接加入到北京一区的区域划分，并绑定token和user，方便后续操作。  
        initChannel(channel, token, "北京一区", User("小明", "123"))
        //返回给此客户端一个空的JSON到clientCode路由
        channel.writeAndFlush("$clientCode|{}")
    }

    /**
     * @desc 在上面方法initChannel后，第一个参数可用client接收，有更丰富的API
     * @param client  channel的高级封装对象
     * @param map      接收的JSON参数，也可以直接使用bean类接收，会自动转换
     * @param clientCode  客户端带过来的需要回传路由信息，用以给客户端精准反馈
     */
    @Handle(code = 501)
    fun hello(client: Client, map: Map<String, String>, clientCode: Int) {
        println(map)
        // 将此客户端加入到房间号为123456的房间中，如果没有则自动创建
        client.joinRoom("123456")
        // 发送给客户端map的消息体到clientCode路由
        client.sendMsg(clientCode, map)
    }
}
```

SocketConfiguration参数如下：

```
        /**
         * Socket启动端口号
         */
        port: Int = 9090,
        /**
         * 心跳事件 - 秒为计时单位
         */
        open var heartTimeout: Long = 5
        /**
         * cpu核心数
         */
        val parallelism: Int = Runtime.getRuntime().availableProcessors(),

        /**
         * netty的boss线程，用于接收网络请求交给work线程
         */
        var bossThreadSize: Int = if (parallelism > 4) 2 else 1,

        /**
         * netty的work线程，用于处理boss传递过来的网络请求
         */
        var workerThreadSize: Int = parallelism / 2 + 1,

        /**
         * 默认通信协议类型，controller参数将根据此进行自动转码
         */
        var defaultProtocol: Protocol = Protocol.JSON,
        /**
         * 消息最大长度
         */
        var maxContentLength:Int = 65535,
        /**
         * 是否开启SSL
         */
        var sslInfo: SslInfo = SslInfo(),

        /**
         * 收到关机指令 kill-15 优先做的操作
         * 处理完之后关闭服务。 会自动等待业务协程处理完毕
         */
        var shutdownEvent: Runnable? = null,

        /**
         * 收到关机指令后，业务最多可等待N毫秒后将强制退出
         */
        var shutdownWaitOverTime:Long = 10000
```

