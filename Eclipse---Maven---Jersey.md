# Caveat
The following instructions have been tested on:

* Eclipse IDE for Enterprise Java Developers (includes Incubating components).
Version: 2020-06 (4.16.0). Build id: 20200615-1200
* Java™ Platform, Standard Edition Development Kit (JDK™) 11 (11.0.10). 
   * Java 11 is a LTS (long-term support) version.
   * OpenJDK community provides long-term support for Java 11.
* Apache Tomcat 9 (9.0.37)
   * Apache Tomcat 9 requires Java 8 or later
   * There is a significant breaking change between Tomcat 9.0.x and Tomcat 10.0.x. 
Tomcat 10 is targetet at Jakarta EE 9. Tomcat 9 is  targeted at Java EE 8.
In particular, Jersey 2.x will not work in Apache Tomcat 10.  

# Instructions:

## Java EE

1. Create a Eclipse Dynamic Web Project (Java EE).
   * `New | Dynamic Web Project` (Dynamic web module version as 3.x)

### Libraries
2. Convert to Maven project

   * Right click. `Configure | Convert to Maven project`

3. Replace the `packaging`, `dependencies`, and `build` sections  of the (auto-generated) file `pom.xml` with the following information:

```xml
	<packaging>war</packaging>
	<dependencies>
		<dependency>
			<groupId>org.glassfish.jersey.containers</groupId>
			<artifactId>jersey-container-servlet</artifactId>
			<version>2.29.1</version>
		</dependency>
		<dependency>
			<groupId>org.glassfish.jersey.inject</groupId>
			<artifactId>jersey-hk2</artifactId>
			<version>2.29.1</version>
		</dependency>
		<!-- https://mvnrepository.com/artifact/org.glassfish/javax.json -->
		<dependency>
			<groupId>org.glassfish</groupId>
			<artifactId>javax.json</artifactId>
			<version>1.1.4</version>
		</dependency>
		<!-- https://mvnrepository.com/artifact/org.glassfish.jersey.media/jersey-media-json-jackson -->
		<dependency>
			<groupId>org.glassfish.jersey.media</groupId>
			<artifactId>jersey-media-json-jackson</artifactId>
			<version>2.27</version>
		</dependency>
		<!-- https://mvnrepository.com/artifact/mysql/mysql-connector-java -->
		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<version>8.0.22</version>
		</dependency>

		<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt -->
		<dependency>
			<groupId>io.jsonwebtoken</groupId>
			<artifactId>jjwt</artifactId>
			<version>0.9.1</version>
		</dependency>
	</dependencies>
	<build>
		<sourceDirectory>src</sourceDirectory>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.3</version>
				<configuration>
					<source>1.11</source>
					<target>1.11</target>
				</configuration>
			</plugin>

			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-war-plugin</artifactId>
				<version>2.6</version>
				<configuration>
					<warSourceDirectory>WebContent</warSourceDirectory>
					<failOnMissingWebXml>false</failOnMissingWebXml>
				</configuration>
			</plugin>
		</plugins>
	</build>
```

3. Update the project.
   * Right click. `Maven | Update Project ...`

### Web apps. Servlets
4. If needed, create a `web.xml` file within the (auto-generated) folder `WebContent | WEB-INF`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="http://xmlns.jcp.org/xml/ns/javaee"
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
	id="WebApp_ID" version="3.1">
	<display-name>NAME-OF-YOUR-PROJECT</display-name>
	<servlet>
		<servlet-name>NAME-OF-YOUR-PROJECT</servlet-name>
		<servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
		<init-param>
			<param-name>jersey.config.server.provider.packages</param-name>
			<param-value>YOUR-PACKAGE-NAME</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>NAME-OF-YOUR-PROJECT</servlet-name>
		<url-pattern>/YOUR-URL-PATTERN</url-pattern>
	</servlet-mapping>
</web-app>
```

- YOUR-PACKAGE-NAME is the name of the package containing the Java classes that implement your APIs. If needed, create this package under the folder `Java Resources | src`.
- YOUR-URL-PATTERN is the URL (within your domain) where your APIs are accessible.

### Example

* Assuming that in your `web.xml` file:

  - NAME-OF-YOUR-PROJECT = `Questionnaire`
  - YOUR-URL-PATTERN = `/rest/*` 
  - YOUR-PACKAGE-NAME = `com.vgu.sqm.questionnaire`

* Suppose that the class `ExampleResource` is declared in the package `com.vgu.sqm.questionnaire`:

```java
package com.vgu.sqm.questionnaire;

import java.sql.SQLException;

import javax.naming.NamingException;
import javax.ws.rs.GET;
import javax.ws.rs.Path;

@Path("/example")
public class ExampleResource {
	@GET
	public String getMessage() throws SQLException, NamingException   {
		return "Hello World!";
	}
}
```

* Run the project on your local Tomcat server. Right click `Run As | Run on Server`
* In your browser, type: 

    http://localhost:8080/Questionnaire/rest/example

* The browser displays:

   Hello World!




http://localhost:8080/Questionnaire/rest/example