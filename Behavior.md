> Behavior顾名思义是为实体类添加行为的接口，弱化了Bootstrap的存在，更像是实体类自身的操作。（实现是基于Bootstrap的二次封装，所以使用时确保此时已存在Bootstrap实例）


## 应用场景
* 简化Rest中的增删改查
* 面向对象业务中的单表操作


## 让实体类实现Behavior

如：
``` 
@Table(name = "user")
public class User implements Behavior<User>{
	
	@Id
	Integer id;
        String name;
	Integer age;
        
        public User (){
        
        }

        public User (int id){
          this.id = id;
        }

	
}

```
User类实现Behavior接口自动拥有了增删改查的行为。

### 插入
```
User user = new User();
user.setName("张三");
user.insert();
```

### 删除
```
User user = new User();
user.setId(1);
user.delete();
```
### 查询

主键查找
```
User user = new User();
user.setId(1);
user = user.findByPk().get();
```
指定字段查找
```
User user = new User();
user.setName("张三");
user = user.findByFields("name").get();
```

### 修改

主键修改

```
user.setName("李四");
user.update();
```

修改指定字段
```
user.update("name");
```

## 多数据源中使用
需要为实体类添加注解@BootstrapId来指定操作用由哪个Bootstrap实例完成。
如：
```

  @Table(name = "user")
  @BootstrapId("system")
  public class User implements Behavior<User>{
    ...
   }

```


