## 新增

### 插入对象

	User user = new User();
	user.setName("张三");
	user.setAge(18);

	bootstrap.query(user).insert();

### 指定字段
	//指定只插入name值
	bootstrap.query(user).setFields("name").insert();

### 排除字段
	//指定插入除name以外字段
	bootstrap.query(user).setExceptFields("name").insert();

### 批量插入
	
	List<User> users = ...

	bootstrap.query(users).insert();

## 删除
	//自动从实体类中取主键删除
	bootstrap.query(user).delete();
	
	//也可简写为(此时不需要User实例)
	bootstrap.query(User.class, 1).delete();

	//等同于
	bootstrap.createSQL("delete from user where id=?",1).update();

## 修改

### 修改对象
	bootstrap.query(user).update();
### 指定字段
	//指定修改name字段
	bootstrap.query(user).setFields("name").update();
### 排除字段
	//指定修改除name以外字段
	bootstrap.query(user).setExceptFields("name").insert();
### 批量修改
	List<User> users = ...
	bootstrap.query(users).update();