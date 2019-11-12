## 主键查询

	//结果为唯一（unique），自动类型转换
	String name = bootstrap.createSQL("select name from user where id=?",1).unique();

	//查询结果为数值
	int age = bootstrap.createSQL("select age from user where id=?",1).unique();

	//查询结果为行
	Map<String,Object> data = bootstrap.createSQL("select id from user where id=?",1).unique();

## 集合查询
	//结果为集合（list），自动类型转换
	List<Map<String,Object>> datas = bootstrap.createSQL("select *from user").list();

	//查询用户表所有姓名
	List<String> names = bootstrap.createSQL("select name from user").list();

## 条件查询

	//添加条件id=1
	Map<String,Object> data =  bootstrap.createSQL("select * from user").addCondition(C.eq("id", 1)).unique();

	//等同于
	Map<String,Object> data =  bootstrap.createSQL("select * from user where id=?",1).unique();

## 实体类映射

	//实体类作为参数查询
	User user =  bootstrap.createSQL("select name from user").addCondition(C.eq("id", 1)).unique(User.class);
	List<User> users = bootstrap.createSQL("select *from user").list(User.class);