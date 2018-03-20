# Spring Cloud Demo 分享!

## 如何使用
1. 安装gitlab 和 TreeSource

    [安装文档](https://github.com/RickJou/SpringCloudDemo/tree/master/readme)

2. 编译打包所有组件

   运行每个组件下的 mvn-package.bat

3. 运行组件

   运行每个组件下的 run-tomcat${port}.bat

   注意启动顺序为:注册中心-->配置中心-->服务生产者-->服务消费者(ribbon和feign)-->zuul网关


## Spring Cloud 版本选择

版本定义是按照伦敦地铁站的名字

**release1:Angel**

**release2:Brixton**

![Spring Cloud版本选择](https://github.com/RickJou/SpringCloudDemo/blob/master/wiki%E8%B5%84%E6%BA%90%E6%96%87%E4%BB%B6/SpringCloud%E7%89%88%E6%9C%AC%E9%80%89%E6%8B%A9.png)

**版本对应组件列表**

![版本控制列表](https://github.com/RickJou/SpringCloudDemo/blob/master/wiki%E8%B5%84%E6%BA%90%E6%96%87%E4%BB%B6/SpringCloud%20%E7%89%88%E6%9C%AC%E6%8E%A7%E5%88%B6%E5%88%97%E8%A1%A8.jpg)

## 分享组件

###  [eureka-register](https://github.com/RickJou/SpringCloudDemo/wiki/01-eureka-register)-- 统一注册中心
###  [configure-center](https://github.com/RickJou/SpringCloudDemo/wiki/02-configure-center) -- 统一配置中心
###  [eureka-producer](https://github.com/RickJou/SpringCloudDemo/wiki/03-eureka-producer) -- 服务提供者
###  [eureka-consumer-feign](https://github.com/RickJou/SpringCloudDemo/wiki/04-eureka-consumer-feign) -- feign实现的服务消费者
###  [eureka-consumer-ribbon](https://github.com/RickJou/SpringCloudDemo/wiki/05-eureka-consumer-ribbon) -- ribbon实现的服务消费者
###  [zuul-api-gateway](https://github.com/RickJou/SpringCloudDemo/wiki/06-zuul-api-gateway) -- zuul实现的api网关

