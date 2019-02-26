### Express 4.0  

* Mini express application

### Typical Application Format

* Basic Routes
* Route Middleware
* Route with Parameters
* Route Middleware for Parameters
* Login routes

> For our application we typically want a server.js file and package.json file. The latter requires a name, which is > whatever name is descriptive. A main, which is usually the server.js. And the dependencies, which is express 4.0.0.

### Express Router

> An instance of express router applies routes and tells our applications to use these routes. All the middleware we want returned to user requests will pass through the use method. With the parameters option we get to pick variables we want included into our routes.  

* Basic Routes express.Router()
* Route Middleware router.use()
* Route with Parameters /hello/:name

### Express JS Middleware

> These are functions that have access to server side programming objects: request, response, next. All elements of the request-response cycle. With these functions we can manipulate these objects to customize data to our specifications. 

![](https://i.imgur.com/3V0Af7s.png)







