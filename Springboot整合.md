springboot项目中引入cdm，会默认以id为default在项目根目录下建立sqlite连接

如需关闭在application.yml文件中添加：
```
cdm:
    enabled: false
```

自定义bootstrap实例，springboot在启动时即会自动创建Bean
```
cdm:
    //开启
    enabled: true
    //定义bootstrapId
    id: default
    //驱动枚举
    driver-option: postgresql
    //连接url
    url:  jdbc:postgresql://127.0.0.1:5432/test
    //用户名密码，没有可以不填，如sqlite数据库
    username: postgres
    password: 123456
    //连接池（可选）
    datasouse-type: Druid
    //事务工厂(可选)
    transaction: online.sanen.cdm.spring.transaction.SpringManagedTransactionFactory
    //控制台打印sql（可选）
    show-sql: false
```