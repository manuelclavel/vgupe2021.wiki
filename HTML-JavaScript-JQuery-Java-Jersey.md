# HTML
- Create a folder `js` within the folder `WebContent`
- Create a file `index.html` within the folder `WebContent` in your Eclipse Dynamic Web/JavaEE project

```html
<head>
<title>Questionnaire</title>
<meta charset="utf-8">
</head>
<body>
	<div>
		<button id="submit_questionnaire_bu">Submit</button>
	</div>

	<script src="https://code.jquery.com/jquery-3.5.1.min.js"
		integrity="sha256-9/aliU8dGd2tb6OSsuzixeV4y/faTqgFtohetphbbj0="
		crossorigin="anonymous"></script>

	<script src="https://code.jquery.com/ui/1.12.1/jquery-ui.min.js"
		integrity="sha256-VazP97ZCwtekAsvgPBSUwPFKdrwD3unUfSGVYrahUqU="
		crossorigin="anonymous"></script>

	<!--custom script-->
	<script src="js/script.js"></script>

</body>
```

# JavaScript/JQuery

```javascript
$(document).ready(function() {
	$("#submit_questionnaire_bu").on("click",
		function(event) {
			getExample()
			getProgramsCount()
		})
})


function getExample() {
	$.ajax({
		type: 'GET',
		url: "rest/example",
		success: function(data, textStatus, jqXHR) {
			alert(data)
		}
	});
}

function getProgramsCount() {
	$.ajax({
		type: 'GET',
		contentType: "application/json",
		url: "rest/programs/count",
		success: function(data, textStatus, jqXHR) {
			alert(data)
		}
	})
}
```


# Java/Jersey
- Create a class `ExampleResource` in the package `com.vgu.sqm.questionnaire` within
the folder `Java Resources | src`.

```java
package com.vgu.sqm.questionnaire;
import javax.ws.rs.GET;
import javax.ws.rs.Path;

@Path("/example")
public class ExampleResource {
	@GET
	public String getMessage()    {
		return "Hello World!";
	}
}
```

- Create a class `ProgramResource` in the package `com.vgu.sqm.questionnaire` within
the folder `Java Resources | src`.
```java
package com.vgu.sqm.questionnaire;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import javax.json.Json;
import javax.json.JsonObject;
import javax.naming.NamingException;
import javax.ws.rs.GET;
import javax.ws.rs.Path;
import javax.ws.rs.core.Response;

@Path("/programs")
public class ProgramResource {

	@Path("/count")
	@GET
	public Response getProgramsCount() throws SQLException, NamingException {

		Connection db = Configuration.getAcademiaConnection();
		try {

			PreparedStatement st = db.prepareStatement("SELECT COUNT(*) as count FROM program");
			ResultSet rs = st.executeQuery();

			int count = 0;

			if (rs.next()) {
				count = rs.getInt("count");
			}
			JsonObject entry = Json.createObjectBuilder().add("count", Integer.toString(count)).build();

			return Response.ok().entity(entry.toString()).build();

		} finally {
			db.close();
		}
	}
}
```

# jQuery.ajax

- **Description:** Perform an asynchronous HTTP (Ajax) request.

- `jQuery.ajax( url [, settings ] )`
  - **url**
    - Type: String
    - A string containing the URL to which the request is sent.
  - **settings**
    - Type: PlainObject
    - A set of key/value pairs that configure the Ajax request. 
      All settings are optional. A default can be set for any option with $.ajaxSetup().


- `jQuery.ajax( [ settings ] )`

## contentType

- default: `'application/x-www-form-urlencoded; charset=UTF-8'`
- Type: Boolean or String
- When sending data to the server, use this content type. 
- **Note**: The W3C XMLHttpRequest specification dictates that the charset is always UTF-8; specifying another charset 
will not force the browser to change the encoding. 
- **Note**: For cross-domain requests, setting the content type to anything other than application/x-www-form-urlencoded, 
multipart/form-data, or text/plain will trigger the browser to send a preflight OPTIONS request to the server.

> A web page may freely embed cross-origin images, stylesheets, scripts, iframes, and videos. Certain "cross-domain" requests, 
> notably Ajax requests, are forbidden by default by the same-origin security policy. CORS defines a way in which a browser 
> and server can interact to determine whether it is safe to allow the cross-origin request.
> It allows for more freedom and functionality than purely same-origin requests, but is more secure than simply 
> allowing all cross-origin requests.

## data
- Type: PlainObject or String or Array
- Data to be sent to the server. If the HTTP method is one that cannot have an entity body, such as GET, 
the data is appended to the URL. 
_When data is passed as a string it should already be encoded using the correct encoding for contentType_.

## dataType 
- Type: String 
- The type of data that you're expecting back from the server.

## success
- Type: Function( Anything data, String textStatus, jqXHR jqXHR )
- A function to be called if the request succeeds. The function gets passed three arguments: 
  - The data returned from the server, _formatted according to the dataType parameter_; 
  - a string describing the status; 
  - and the jqXHR object.

## url 
- Type: String
- A string containing the URL to which the request is sent.


# Jersey
- Jersey is a framework for developing RESTful Web Services in Java. 
- It is a reference implementation of the Java API for RESTful Web Services (JAX-RS) specification.

## JAX-RS @PathParam

> The JAX-RS @PathParam _annotation_ **binds** the value of a URI template parameter 
> or a path segment containing the template parameter to a resource **method parameter**, 
> resource class field, or resource class bean property. 

## JAX-RS @Produces
> The JAX-RS @Produces _annotation_  specifies the type of output this method (or web service) will produce. 

## JAX-RS @Consumes
> The JAX-RS @Consumes _annotation_  is used to specify the MIME media types a REST resource can consume. 

***


# Example
## Inserting a new academic year (code, name) in the database

## HTML/Javascript/JQuery
```javascript

// new_button is a button-element declared somewhere
// new_academic_year_code is an input-element declared somewhere
// new_academic_year_name is an input-element declared somewhere.

$("#new_button").click(function() {
  var new_academic_year_code = document.getElementById("new_academic_year_code")
  var new_academic_year_name = document.getElementById("new_academic_year_name")
  var code = $(new_academic_year_code).prop("value")
  var name = $(new_academic_year_name).prop("value")
  // maybe some added code for input validation
  insertAcademicYear(code, name);
}
			

```javascript
function insertAcademicYear(code, name) {
	let academicyear = {
		"code": code,
		"name": name
	};
	$.ajax({
		type: 'POST',
		contentType: "application/json",
		url: "rest/academia/academicyears",
		data: JSON.stringify(academicyear),
		dataType: "text",
		success: function(data, textStatus, jqXHR) {
			alert(data)
		}
	})
}
```

## Deleting an academic year (id) in the database 
```javascript
function deleteAcademicYear(id) {
	$.ajax({
		type: 'DELETE',
		contentType: "application/json",
		url: "rest/academia/academicyears/" + id,
		dataType: "text",
		success: function(data, textStatus, jqXHR) {
			alert(data)
		}
	})
}

```

## Java/Jersey
- Create a class `AcademicYear`
```java
package com.vgu.sqm.mas.model;

public class AcademicYear {
	private String name;
	private String code;
	
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public String getCode() {
		return code;
	}
	public void setCode(String code) {
		this.code = code;
	}	
}

```

- Create a class `AcademiaResource`


```java
package com.vgu.sqm.mas.resources;

@Path("/academia")
public class AcademiaResource {

	/* academic years */
	@Path("/academicyears")
	@GET
	public Response getAcademicYears() throws SQLException, NamingException {

		Connection db = Configuration.getAcademiaConnection();
		try {
			JsonArrayBuilder academicYearsArrayBuilder = Json.createArrayBuilder();
			PreparedStatement st = db.prepareStatement(
					"SELECT code as code, name as name, 
                                         academic_year_id as academic_year_id FROM academic_year");
			ResultSet rs = st.executeQuery();

			while (rs.next()) {
				JsonObject entry = Json.createObjectBuilder()
                                           .add("academic_year_id", rs.getInt("academic_year_id"))
                                           .add("code", rs.getString("code"))
                                           .add("name", rs.getString("name")).build();	
                         academicYearsArrayBuilder.add(entry);
			}
 			return Response.ok().entity(academicYearsArrayBuilder.build().toString()).build();
		}

		finally {
			db.close();
		}
	}

	@Path("/academicyears")
	@POST
	@Consumes(MediaType.APPLICATION_JSON)
	public Response insertAcademicYear(AcademicYear academicyear) throws SQLException, NamingException {

		Connection db = Configuration.getAcademiaConnection();
		try {
			PreparedStatement st;
			try {
				st = db.prepareStatement("INSERT INTO academic_year (code, name) 
                                                          VALUES (?, ?)");
				st.setString(1, academicyear.getCode());
				st.setString(2, academicyear.getName());
				st.executeUpdate();
				return Response.ok().entity("New academic year successfully inserted").build();

			} catch (SQLException e) {
				e.printStackTrace();
				return Response.ok().entity(e.toString()).build();
			}

		}

		finally {
			db.close();
		}
	}

	@Path("/academicyears/{id}")
	@DELETE
	public Response deleteAcademicYear(@PathParam("id") int id) throws SQLException, NamingException {

		Connection db = Configuration.getAcademiaConnection();
		try {
			PreparedStatement st;
			try {
				st = db.prepareStatement("DELETE FROM academic_year 
                                                         WHERE academic_year_id = ?");
				st.setInt(1, id);
				st.executeUpdate();
				return Response.ok().entity("Academic year successfully deleted").build();

			} catch (SQLException e) {
				e.printStackTrace();
				return Response.ok().entity(e.toString()).build();
			}

		}

		finally {
			db.close();
		}
	}

```
