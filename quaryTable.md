# 表查询（行数据→实体类）

## 指定表名

	//手动指定表名
    List<Map<String,Object>> list = bootstrap.queryTable("user").list();
    
    //实体类对应
    List<Map<String,Object>> list = bootstrap.queryTable(User.class).list();

## 条件筛选
	
	//获取id大于10的结果
	List<Map<String,Object>> list = bootstrap.queryTable(User.class).addCondition(C.gt("id", 10)).list();

### 多条件查询
	// id>10 且 age<18
	List<Map<String,Object>> list = bootstrap.queryTable(User.class).addCondition(conds->{
			conds.add(C.gt("id", 10));
			conds.add(C.lt("age", 18));
		}).list();	

### 条件的且和或关系

追加条件默认为且，如需自定义关系可以这么写：

	//查询id>10或age<18
	List<Map<String,Object>> list = bootstrap.queryTable(User.class).addCondition(conds->{
			conds.add(C.buid("id", Cs.GT,10));
			conds.add(C.buid("age", Cs.LT,18, Associated.OR));
		}).list();


### 复合条件

	List<Map<String,Object>> list = bootstrap.queryTable(User.class).addCondition(conds->{
	
			//添加复合条件
			conds.add(C.composite(composite->{
				composite.add(C.buid("id", Cs.GT, 10,Associated.OR));
				composite.add(C.buid("age", Cs.LT,18, Associated.OR));
				//...  
				//这里不管添加多少条件都将合并为一个复合条件代入查询
			},Associated.OR));
			
			conds.add(C.eq("sex", 1));
			
		}).list();

## 分页
	
	//使用limit， 效果等同于Mysql（内部根据不同数据库会有不同实现）
	List<Map<String,Object>> list = bootstrap.queryTable(User.class).limit(0,10).list();

## 排序
	//Id倒叙排序
	List<Map<String,Object>> list = bootstrap.queryTable(User.class).limit(0,10).sort(Sorts.DESC, "id").list();

	//Id正序排序
	List<Map<String,Object>> list = bootstrap.queryTable(User.class).limit(0,10).sort(Sorts.ASC, "id").list();
