# JDBC
- Java Database Connectivity (JDBC) is an application programming interface (API) for the programming language Java, which defines how a client may access a database. 
- It is a Java-based data access technology used for Java database connectivity. It is part of the Java Standard Edition platform, from Oracle Corporation.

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

# Context

- This interface represents a naming context, which consists of a set of name-to-object bindings. 
- It contains methods for examining and updating these bindings. 

## Naming Environment for J2EE Application Components

- The namespace for objects looked up in a J2EE environment is organized into different subcontexts, with the standard prefix `java:comp/env`. In particular,
  - Resource Manager = JDBC
  - Connection Factory Type = `javax.sql.DataSource`
  - JNDI Subcontext = `java:comp/env/jdbc`

	
## Configuring Resources in a Web Application

- The resources that you use in a Web application are generally deployed externally to the Web application. 

- To use external resources in the Web application, you resolve the JNDI resource name that the application using deployment descriptors. 

### Tomcat
- To declare a JNDI DataSource for the MySQL database above, create a Resource XML element:
- Add this element inside the root element <Context> in a `context.xml file`. There are two places where the context.xml file can reside (create one if not exist):
  - Inside `/META-INF` directory of a web application: the JNDI DataSource is only available to the application itself, thus it cannot be shared among other ones. In addition, this makes the configuration dependent on the application.
  - Inside `$CATALINA_BASE/conf` directory: this is the preferred place because the JNDI DataSource will be available to 
all web applications and it's independent of any applications.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Context>               
<Resource name="jdbc/your-own-database" auth="Container" type="javax.sql.DataSource"
               maxTotal="100" maxIdle="30" maxWaitMillis="10000"
               username="your-own-db-user" password="your-own-db-password" driverClassName="com.mysql.cj.jdbc.Driver"
               url="jdbc:mysql://localhost:3306/your-own-database"/>        
</Context>
```
	

#### Maven. Dependency. MySQL Connector Java
- JDBC Type 4 driver for MySQL

```xml
<!-- https://mvnrepository.com/artifact/mysql/mysql-connector-java -->
		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<version>8.0.22</version>
		</dependency>
```
# Example
```java
@Path("/questionnaire")
public class QuestionnaireResource {
	
	@Path("/message")
	@GET
	public Response getMessage() throws SQLException, NamingException   {
		
		Connection db = Configuration.getAcademiaConnection();
		try {
			
			PreparedStatement st = db.prepareStatement(
					"SELECT COUNT(*) as count FROM program"
					);
			ResultSet rs = st.executeQuery();
			
			int count = 0;
			
			if (rs.next()) {
				count = rs.getInt("count");
			}
			
			
		
		JsonObject entry = Json.createObjectBuilder()
				.add("count", Integer.toString(count)).build();
				
		return Response.ok().entity(entry.toString()).build();
		
		}
		finally {
			db.close();
		}
	}
}

```