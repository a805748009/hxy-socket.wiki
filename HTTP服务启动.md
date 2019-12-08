一、mvn install 打包项目，然后导入依赖
      
```
        <dependency>
            <artifactId>nafos</artifactId>
            <groupId>hxy</groupId>
            <version>1.3.0-release</version>
        </dependency>
```

二、启动main函数


```
@ComponentScan(value = ["com", "nafos"])
class HttpRun

fun main() {
    httpServer(HttpConfiguration(port = 8665)).start(HttpRun::class.java)
}

@Controller("/test")
class TestController {

    /**
     * 用get方式请求  ip:port/test/hello   即可进入一下方法。
     * @param: map 接收get参数的map类型 可不接受此参数，如果没有get参数
     * @param: nsRequest request，可不接受此参数，如果不需要处理文件，IP等信息
     * @param: nsRespone respone，可不接受此参数，此方式一般用来设置头部信息或者返回参数，如果是普通参数返回，直接return即可
     */
    @Get("/hello")
    fun hello(map: Map<String, String>, nsRequest: NsRequest, nsRespone: NsRespone): Any {
        println(map)
        println(nsRequest.uri)
        nsRespone.setCookie("jessionId","d1654aw6d489w74d")
        return map
    }

    /**
     * 用post方式请求  ip:port/test/hello   即可进入一下方法。
     * OK() 返回的是一个空JSON
     */
    @Post("/hello")
    fun helloPost(): Any {
        return OK()
    }


}

```

以上方式为kotlin方式启动，java方式同样如此，转换下代码就好。
HttpConfiguration中有众多参数如下

```
        /**
         * HTTP启动端口号
         */
        var httpPort: Int = 8080,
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
         * 设置option头部信息，一般用来设置跨域请求允许通过的头部
         */
        var crossHeads: MutableMap<String, String> = mutableMapOf(),
        /**
         * 收到关机指令后，业务最多可等待N毫秒后将强制退出
         */
        var shutdownWaitOverTime:Long = 10000
```




ps:记得一定要扫描nafos包哦。