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

# Example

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
				st = db.prepareStatement("INSERT INTO academic_year (code, name) VALUES (?, ?)");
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
				st = db.prepareStatement("DELETE FROM academic_year WHERE academic_year_id = ?");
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
