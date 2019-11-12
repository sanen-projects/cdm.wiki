Bootstrap作为引导器存在，拿到Bootstrap实例即可直接对数据库操作，常用构造方式有以下2种:

##  函数式
    
    Bootstrap bootstrap = Bootstraps.load("default", configuration->{
    			configuration.setDriverOption(DriverOption.MYSQL_NEW);
    			configuration.setUrl("jdbc:mysql://127.0.0.1:3306/test?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true");
    			configuration.setUsername("root");
    			configuration.setPassword("123456");
    		});
    		
			//打印当前连接所有表名（测试输出）
    		System.out.println(bootstrap.dataInformation().getTableNames());

## builder模式

    Bootstrap bootstrap = Bootstraps.newBuilder("default")
					.setDriver(DriverOption.MYSQL_NEW)
    				.setUrl("jdbc:mysql://127.0.0.1:3306/test?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true")
    				.setUsername("root").setPassword("123456").build();
    		
    		// 打印当前连接所有表名(测试输出)
    		System.out.println(bootstrap.dataInformation().getTableNames());