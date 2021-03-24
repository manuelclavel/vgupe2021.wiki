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
	})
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

- Create 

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
