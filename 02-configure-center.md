### 重要配置
[application.properties](https://github.com/RickJou/SpringCloudDemo/blob/master/configure-center/src/main/resources/application.properties)

### 注意事项
* gitlib账号密码

    `spring.cloud.config.server.git.username=ConfigureCenterAdmin`
    `spring.cloud.config.server.git.password=12345678`

* git仓库路径配置  

     仓库地址  
    `spring.cloud.config.server.git.uri=http://internal.gitlab.com/gitlab/root/spring-cloud-demo.git`

     在仓库中配置文件存放地址,注意:以下配置代表每个项目的配置文件都存放在contents-repository/config文件夹下  
    `spring.cloud.config.server.git.search-paths=contents-repository/config/{application}`

* 强制从git服务器拉取

    `spring.cloud.config.server.git.force-pull=true`

* 安全保护
    所有客户端都必须使用以下账号密码才能访问config server

    `security.user.name=config-center-user`  
    `security.user.password=12345678`

