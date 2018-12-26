# Structure instance
Bootstrap exists as the bootstrap for the entire program, usually created using factory methods,Each instance represents a database connection.

### BootStrapFactoty load(Object bootStrapId, Consumer<Obstract> consumer)

 **bootStrapId** - User index instance

 **consumer** - Parameter Settings

	Bootstrap bootstrap = BootStrapFactoty.load("sys", obstract -> {
				//Setting up database drivers
				obstract.setDriver(Driven.MYSQL);
				//Set the connection pool category to DBCP by default
				obstract.setDataSouseType(DataSouseType.Druid);
				obstract.setUrl("jdbc:mysql://127.0.0.1:8811/test?useSSL=false");
				obstract.setUsername("zs");
				obstract.setPassword("123456");
				//Formatting SQL output
				obstract.setFormat(true);
				//Whether to print SQL statements
				obstract.setShowSql(true);
			});

If more than one connection exists in your program, you can call **BootStrapFactoty.get("bootstrapId")** to get the response connection instance, or add **@BootStrapID ("id")** annotation to the entity class

