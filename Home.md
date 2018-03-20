# Spring Cloud Demo 分享!

## 如何使用
1. 安装gitlab 和 TreeSource

    [安装文档](https://github.com/RickJou/SpringCloudDemo/tree/master/readme)

2. 编译打包所有组件

   运行每个组件下的 mvn-package.bat

3. 运行组件

   运行每个组件下的 run-tomcat${port}.bat

   注意启动顺序为:注册中心-->配置中心-->服务生产者-->服务消费者(ribbon和feign)-->zuul网关

## 组件

###  [eureka-register](https://github.com/RickJou/SpringCloudDemo/wiki/01-eureka-register)-- 统一注册中心
###  [configure-center](https://github.com/RickJou/SpringCloudDemo/wiki/02-configure-center) -- 统一配置中心
###  [eureka-producer](https://github.com/RickJou/SpringCloudDemo/wiki/03-eureka-producer) -- 服务提供者
###  [eureka-consumer-feign](https://github.com/RickJou/SpringCloudDemo/wiki/04-eureka-consumer-feign) -- feign实现的服务消费者
###  [eureka-consumer-ribbon](https://github.com/RickJou/SpringCloudDemo/wiki/05-eureka-consumer-ribbon) -- ribbon实现的服务消费者
###  [zuul-api-gateway](https://github.com/RickJou/SpringCloudDemo/wiki/06-zuul-api-gateway) -- zuul实现的api网关
