**步骤**
1. clone源码后，install下，下载所有的依赖
2. 如果是nacos，需要修改自己的注册中心（application.properties application-dev.properties）
3. 运行dubbo-admin-server下target生成的jar包，java -jar XX.jar启动或者nohup 启动
4. 运行node项目 dubbo-admin-ui, run with npm run dev  

**nacos注册中心**   
`admin.registry.address=nacos://192.168.31.211:8848?namespace=cc5d72f5-9270-492c-8a1b-39cd83f34f39`  
`admin.config-center=nacos://192.168.31.211:8848`  
`admin.metadata-report.address=nacos://192.168.31.211:8848`  

**dubbo-admin-server 运行命令**  
`java -jar dubbo-admin-server-0.7.0-SNAPSHOT.jar`

**dubbo-admin-ui 运行命令**  
`npm run dev `

**访问端口**  
* dubbo-admin-server 38080,可自行修改  
* dubbo-admin-ui 38082,可自行修改  