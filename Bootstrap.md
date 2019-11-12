> Bootstrap作为引导器存在，一个实例代表一个数据源连接，创建完Bootstrap即可操作数据库。

## 创建Bootstrap

常用构造方式有以下2种:

函数式
```
Bootstrap bootstrap = Bootstraps.load("default", configuration->{
	configuration.setDriverOption(DriverOption.MYSQL_CJ);
	configuration.setUrl("jdbc:mysql://127.0.0.1:3306/test?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true");
	configuration.setUsername("root");
	configuration.setPassword("123456");
});
			    		
//打印当前连接所有表名（测试输出）
System.out.println(bootstrap.dataInformation().getTableNames());
```
builder模式
```
Bootstrap bootstrap = Bootstraps.newBuilder("default")
	.setDriver(DriverOption.MYSQL_CJ)
    	.setUrl("jdbc:mysql://127.0.0.1:3306/test?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true")
    	.setUsername("root").setPassword("123456").build();
    		
// 打印当前连接所有表名(测试输出)
System.out.println(bootstrap.dataInformation().getTableNames());
```

## 生命周期

* 用Bootstraps创建的实例会在系统运行时一直存在，直到Bootstraps.remove(bootstrapId);
* 同时任何时候想拿到Bootstrap实例只需要通过创建时指定的id获取：Bootstraps.get(bootstrapId);
