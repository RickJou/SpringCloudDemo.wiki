### 重要配置
[application.properties](https://github.com/RickJou/SpringCloudDemo/blob/master/zuul-api-gateway/src/main/resources/application.properties)

### 注意事项
* 两个不同的配置文件分别使用1001和1002对外提供注册服务

    `server.port=1001`  
    `server.port=1002`

* 使用默认的映射规则,如:

    以下配置是将网关接收到/eureka-consumer-ribbon/** 的请求在经过过滤器处理后分发到eureka-consumer-ribbon服务

    `#zuul.routes.eureka-consumer-ribbon.path=/eureka-consumer-ribbon/**`

    `#zuul.routes.eureka-consumer-ribbon.serviceId=eureka-consumer-ribbon`

* 关闭默认的映射配置

    基于安全的考虑,如果不使用默认的映射,那么一定要关闭!

    `#zuul.ignored-services=*`

* 不使用默认的映射规则,如:

    以下配置是将网关接收到/**eureka-consumer-A**/** 的请求在经过过滤器处理后分发到eureka-consumer-ribbon服务

    `zuul.routes.eureka-consumer-ribbon.path=/eureka-consumer-A/**`

    `zuul.routes.eureka-consumer-ribbon.serviceId=eureka-consumer-ribbon`