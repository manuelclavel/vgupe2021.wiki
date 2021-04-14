# Javascript
## To handle cookies
- [js-cookie](https://github.com/js-cookie/js-cookie)

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/js-cookie/2.2.1/js.cookie.min.js" 
integrity="sha512-Meww2sXqNHxI1+5Dyh/9KAtvI9RZSA4c1K2k5iL02oiPO/RH3Q30L3M1albtqMg50u4gRTYdV4EXOQqXEI336A==" 
crossorigin="anonymous"></script>
```
#### Examples

```javascript
var cookie = Cookies.get("sqmvsa"); 
Cookies.remove('sqmvgu', { path: '/' }); 
```

# Java
## To handle cookies
- [NewCookie](https://docs.oracle.com/javaee/7/api/javax/ws/rs/core/NewCookie.html)

```java
import javax.ws.rs.core.NewCookie;
```

Used to create a new HTTP cookie, transferred in a response.

### Example
```java
NewCookie cookie = new NewCookie("sqmvsa", authToken, "/", "", "auth_token", NewCookie.DEFAULT_MAX_AGE, false);

return Response.ok("OK").cookie(cookie).build();
```

## To handle JWT tokens
- [jjwt](https://github.com/jwtk/jjwt/)

- Note: the following dependency is obsolete (but still  working for certain, simple scenarios).
Check the link above for the latest installation dependencies.

```xml
<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt -->
  <dependency>
     <groupId>io.jsonwebtoken</groupId>
     <artifactId>jjwt</artifactId>
     <version>0.9.1</version>
</dependency>
```
#### Examples
```java
   private String issueToken(User authUser) throws NamingException {
    	 // Issue a JWT token	
    	 // Signing key  
    	 String key = Configuration.getKey();
         String authToken = Jwts.builder()
        	.claim("role", authUser.getRole())
        	.signWith(SignatureAlgorithm.HS512, key)
        	.compact();
         return authToken;
    }
```

			  
