
## Architecture of matchmydev-projects

### Presentation layer
* The visual interface which allows the user to interact with the application 
* It interchanges with API services.

### Business logic layer
* API accepts user requests from the browser, processes them, and determines the routes through which the data will be accessed. 
* API allows sharing of information between Front and DB
* API provides services to the client side

### Data management layer
* DB stocks all the date
* DB allows the manipulation  of data
* DB guarantees the correct flow of creating, updating, and deleting data

![Architecture of matchmydev](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/oc81znoxzwr1lbkyna1h.jpeg)

## Matchmydev MPA Frontend Architecture.
The whole project Matchmydev is a multi-page application. Different functions of applications like authentification,  skills, profiles, and projects are different single-page applications that will communicate with each other.

### MPA

Multi-page application is the most popular design pattern on the web but it demands reloading a web page to load or send data from or to the server from the user browser.
 

## Matchmydev-projects SPA Frontend architecture.
For Matchmydev-projects we use SPA design pattern.

### SPA 
This is the more and more used architecture even for big companies like Twitter or Facebook. It doesn't need a reload to navigate between different views of the page.  A SPA moves logic from the server to the client, with the role of the web server evolving into a pure data API or web service.
**The advantages to use SPA **
* high speed to load, ease, and effectiveness
* mobile friendly
* easier navigation
* simplified development model ( the application is usually fully coded in the server, and data and UI state in the server are shared in the same memory space with no need for custom client/server communication bridges )  

## What is a REST API? 

An API, or application programming interface, is a set of rules that define how applications or devices can connect to and communicate with each other. A REST API is an API that conforms to the design principles of the REST, or representational state transfer architectural style.  REST provides a relatively high level of flexibility and freedom for developers. This flexibility is just one reason why REST APIs have emerged as a common method for connecting components and applications in a microservices.

## JSON format
**JSON** (JavaScript Object Notation) is the most widely used **data format for data interchange** on the web. 
JSON is a human-readable as well as a machine-readable format. At present JSON is a privileged format because it is easy to understand and write. So while applications/libraries can parse the JSON documents – humans can also look at the data and derive the meaning from it.
JavaScript provides excellent support for producing (serializing) and consuming (deserializing) JSON data.
The standard file type for storing a JSON document in the filesystem is .json.

## Error handling

In this project, We will take into account several possible HTTP errors. Here are the main ones : 

**Error 400 bad request**

A 400 Bad Request Error occurs when a request sent to the website server is incorrect or corrupt, and the server receiving the request can’t understand it.
There are various root causes that can trigger the 400 Bad Request error : Url String Syntaxt error for example. 

**Error 401 unauthorized**
 
The 401 error is an HTTP status code that means the page you were trying to access cannot be loaded until you first log in with a valid user ID and password.

**Error 403 forbidden**

The 403 (Forbidden) status code indicates that the server understood the request but refuses to authorize it.. 

**Error  404  not found**

The 404 Bad Request Error is a response from the server stating that the request could not be found. It indicates that the browser was able to communicate with the server, but the requested page that the client is trying to view could not be generated.

**Error 500 internal servor error**

The 500 status code "internal server error"  it's an error on the server-side. This means that the server encountered something unexpected that prevented it from fulfilling the request.


