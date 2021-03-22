# Data source
[DataSource](https://docs.oracle.com/en/java/javase/11/docs/api/java.sql/javax/sql/DataSource.html)

- A factory for connections to the physical data source that this DataSource object represents. 
- An alternative to the DriverManager facility, a DataSource object is the preferred means of getting a connection. An object that implements the DataSource interface will typically be registered with a naming service based on the Java™ Naming and Directory (JNDI) API.

- The DataSource interface is implemented by a driver vendor. 
- A DataSource object is retrieved through a lookup operation and then used to create a Connection object.

```java
public class Configuration {
	 
	
	public static Connection getAcademiaConnection() throws SQLException, NamingException {
		
		Context initContext = new InitialContext();
		Context envContext = (Context) initContext.lookup("java:comp/env"); 
		DataSource ds = (DataSource) envContext.lookup("jdbc/your-own-database");
		return ds.getConnection();
	} 
}
```