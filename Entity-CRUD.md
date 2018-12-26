To the User.class, for example

	@BootStrapID("defaultId")
	public class User implements BasicBean{
		
		int id;
		
		String name;
		
		//A number of fields ...
		
		public String primarykey() {
			return "id";
		}
	
	}

## Insert

    bootstrap.query(user).insert();

### Insert user and specify fields

	bootstrap.query(user).setFields("name").insert();



### Insert user and specify except fields

	bootstrap.query(user).setExceptFields("name").insert();

## Delete

	//The primary key to delete
	bootstrap.query(user).delete();

	//Sql
	bootstrap.createSQL("delete from user where id>?",1).update();


## Update
	
	bootstrap.query(user).update();

## Select

Complex conditional queries can be created by combining functions

### Conditions for

	User user = bootstrap.query(User.class).addCondition("id", Cs.EQUALS,1).unique();

	//Basic conditions
	List<User> users = bootstrap.query(User.class).addEntry(User.class).addCondition("id", Cs.GT,1).limit(0,10).list();

	//Many conditions
	List<User> users = bootstrap.query(User.class).addEntry(User.class).addCondition(conditions->{
			conditions.add(C.gt("id", 10));
			conditions.add(C.startWith("name", "T"));
		}).limit(0,10).list();

	
	//Compound conditions
	List<User> users = bootstrap.query(User.class).addEntry(User.class).addCondition(conditions->{
			conditions.add(C.buid(compositeCondition->{
				compositeCondition.add(C.gt("id", 10));
				compositeCondition.add(C.startWith("name", "T"));
			}));
		}).limit(0,10).list();

### The primary key to find

	bootstrap.query(User.class,1).find();

