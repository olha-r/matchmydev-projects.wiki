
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
This is the more used architecture even for big companies like Twitter or Facebook. It doesn't need a reload to navigate between different views of the page.  A SPA moves logic from the server to the client, with the role of the web server evolving into a pure data API or web service.
**The advantages to use SPA **
* high speed to load, ease, and effectiveness
* mobile friendly
* easier navigation
* simplified development model ( the application is usually fully coded in the server, and data and UI state in the server are shared in the same memory space with no need for custom client/server communication bridges )  

## What is a REST API? 

An API signifie application programming interface. It is a set of rules that define how applications or devices can communicate with each other. A REST API is a representational state transfer architectural style. API conforms to the design principles of the REST. REST provides a relatively high level of flexibility and freedom for developers. This flexibility is just one reason why REST APIs have became a common method for connecting components and applications in a microservices.

## JSON format
**JSON** (JavaScript Object Notation) is the most widely used **data format for data exchange between clients and servers ** on the web. 
JSON is a human-readable as well as a machine-readable format. At present JSON is a privileged format because it is easy to understand and write. Applications/libraries can parse the JSON documents – humans can also look at the data and derive the meaning from it.
JavaScript provides excellent support for producing (serializing) and consuming (deserializing) JSON data.
The standard file type for storing a JSON document in the filesystem is .json.

## Error handling

In this project, We will take into consideration many types of errors in HTTP. Here are the most common : 

**Error 400 bad request**

A 400 Bad Request Error occurs when a request sent to the server is incorrect or corrupt, and the server who receive the request can’t understand it.
There are various root causes that can trigger the 400 Bad Request error : Url String Syntaxt error for example. 

**Error 401 unauthorized**
 
The 401 error is an HTTP status code that means the page you are trying to access cannot be loaded until you first log in with a valid user ID and password.

**Error 403 forbidden**

The 403 response code indicates that the server understood the request but refused to authorize it.. 
It means that a client is forbidden from accessing a valid URL.

**Error  404  not found**

The 404 Bad Request Error is a response from the server stating that the request could not be found. It indicates that the browser was able to communicate with the server, but the requested page that the client is trying to view cannot not be found.

**Error 500 internal servor error**

The 500 status code "internal server error"  it's an error on the server-side. It means that the server encountered something unexpected that prevented it from fulfilling the request.

## Routing 

In the context of client-side JavaScript, routing is the process of taking the URL hash ( everything after the # in location ) and converting the hash pattern into an action inside our application.
The key concept in routing is that it connects hash patterns with views in our application to organise the states of the application, switching between different views, each view has unique URL.
That is why we decided to use routing, which will allow to move between pages easily and very quickly. 

## Module 

We decided to use module to divise our code into "hermetic" modules, to do isolate scripting tasks, thus avoiding unintended interactions with the rest of our code.
It will be easy to maintain, more readable and better structured by organising them in the form of modules, thus minimising the risks of involuntary interaction.
Using modules is dependent on the import and export statements and modern browsers have started to support module functionality natively, so it will be easy to import them where needed.

## Structure of the project 

We divided our project according to to the main roles so we created front-end section called front-vanilla. It consists of two main folders src and resources.
Src folder has components, resources and the main file index.html
Components folder has errors folder, project-create folder and menu file. Inside error folder, we have four modules to handle errors. Inside project-create folder, we have form modules to create the form.
Resources folder has a static data that we will use in the project. It includes i18n, css and images.
I18n has json file to apply internationalisation in the project.
At the root of the project, we defined three basic modules: init, router and messages.

