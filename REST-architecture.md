# Web services
- A web service is a collection of open protocols and standards used for exchanging data between applications or systems. 
- Software applications written in various programming languages and running on various platforms can use web services to exchange data over computer networks like the Internet in a manner similar to inter-process communication on a single computer. 
- This interoperability (e.g., between Java and Python, or Windows and Linux applications) is due to the use of open standards.


# REST architecture
- REST stands for REpresentational State Transfer (Roy Fielding, 2000).
- REST is web standards based architecture and uses HTTP Protocol. 
  - `GET` − Provides a read only access to a resource.
  - `POST` − Used to create a new resource.
  - `DELETE` − Used to remove a resource.
  - `PUT` − Used to update a existing resource or create a new resource.
- In REST architecture, a REST Server simply provides access to resources and a REST client accesses and modifies the resources. 
- Each resource is identified by URIs/ global IDs. 
- REST uses various representation to represent a resource like text, JSON, XML. JSON is the most popular one.

# RESTful web services
- Web services based on REST Architecture are known as RESTful web services. 
- These web services uses HTTP methods to implement the concept of REST architecture. 
- A RESTful web service usually defines a URI (Uniform Resource Identifier) for a service, provides resource representation such as JSON and set of HTTP Methods.

# More details

## Messages
- RESTful Web Services make use of HTTP protocols as a medium of communication between client and server. 
  - A client sends a message in form of a HTTP Request and the server responds in the form of an HTTP Response. 

### Request
- An HTTP Request has five major parts
  - Verb − Indicates the HTTP methods such as `GET`, `POST`, `DELETE`, `PUT`, etc.
  - URI − Uniform Resource Identifier (URI) to identify the resource on the server.
  - HTTP Version − Indicates the HTTP version. For example, HTTP v1.1.
  - Request Header − Contains metadata for the HTTP Request message as key-value pairs. 
For example, client (or browser) type, format supported by the client, format of the message body, cache settings, etc.
  - Request Body − Message content or Resource representation.
## Response
- An HTTP Response has four major parts −
  - Status/Response Code − Indicates the Server status for the requested resource. For example, 404 means resource not found and 200 means response is ok.
  - HTTP Version − Indicates the HTTP version. For example HTTP v1.1.
  - Response Header − Contains metadata for the HTTP Response message as key-value pairs. For example, content length, content type, response date, server type, etc.
  - Response Body − Response message content or Resource representation.

## Addressing
- Addressing refers to locating a resource or multiple resources lying on the server. 
- Each resource in REST architecture is identified by its URI (Uniform Resource Identifier). A URI is of the following format:
```
    <protocol>://<service-name>/<ResourceType>/<ResourceID>
```

- Purpose of an URI is to locate a resource(s) on the server hosting the web service. 
- Another important attribute of a request is **VERB** which identifies the operation to be performed on the resource. 
- The following are important points to be considered while designing a URI −
  - Use Plural Noun − Use plural noun to define resources. For example, we've used users to identify users as a resource.
  - Avoid using spaces − Use underscore (_) or hyphen (-) when using a long resource name.
  - Use lowercase letters − Although URI is case-insensitive, it is a good practice to keep the url in lower-case letters only.
  - Use HTTP Verb − Always use HTTP Verb like `GET`, `PUT` and `DELETE` to do the operations on the resource. 
It is not good to use operations name in the URI.

## Methods
- RESTful web service makes heavy uses of HTTP verbs to determine the operation to be carried out on the specified resource(s). 
  - `GET` operations are read only and are safe.
  - `PUT` and `DELETE` operations are idempotent means their result will always same no matter how many times these operations are invoked.
  - `PUT` and `POST` operation are nearly same with the difference lying only in the result where `PUT` operation is idempotent and `POST` operation can cause different result.
