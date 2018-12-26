CDM recommends using mapping between entity classes and database tables to manipulate databases.It also defaults to at least one primary key field per table



# BasicBean

The entity classes supported by the CDM must be implementation classes of **BasicBean**.
Implement this interface with a unique method primarykey() that returns the primarykey field name of the corresponding table.

	public interface BasicBean {
	
		/**
		 * Gets the primary key name
		 * 
		 * @return - The primary key, if it returns null, <strong>id</strong> to be the
		 *         primary key by default<br>
		 */
		String primarykey();
	}

For example, in the following example, User returns **"id"** if the primary key field of the corresponding table is **id**

	public class User implements BasicBean{
		
		int id;
		
		String name;
		
		//A number of fields,Getter and Setter ...
	
		public String primarykey() {
			return "id";
		}
	
	}

# Behavior

In addition to the BasicBean interface, the Behavior interface is also provided to support [DDD](https://www.jdon.com/ddd.html "DDD模式") mode

	public interface Behavior<T> extends BasicBean

It assigns the **CRUD** operations to the entity class itself as actions
The entity class that implements the Behavior interface can operate like this

	Bootstrap bootstrap = BootStrapFactoty.load("defaultId", obstract -> {
				obstract.setDriver(Driven.MYSQL);
				obstract.setUrl("jdbc:mysql://127.0.0.1:8811/test?useSSL=false");
				obstract.setUsername("root");
				obstract.setPassword("root");
			});
			

	User user = new User();
	user.createTable();
	user.setName("Tom");
	user.insert();

