# Read
## Using Express Middleware
[Link](https://expressjs.com/en/guide/using-middleware.html)
Express is a routing and middleware web framework that has minimal functionality of its own: An Express application is essentially a series of middleware function calls.

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

### Middleware functions can perform the following tasks:

* Execute any code.
* Make changes to the request and the response objects.
* End the request-response cycle.
* Call the next middleware function in the stack.
If the current middleware function does not end the request-response cycle, it must call next() to pass control to the next middleware function. Otherwise, the request will be left hanging.

### An Express application can use the following types of middleware:

* Application-level middleware
* Router-level middleware
* Error-handling middleware
* Built-in middleware
* Third-party middleware
You can load application-level and router-level middleware with an optional mount path. You can also load a series of middleware functions together, which creates a sub-stack of the middleware system at a mount point.


## Express Middleware
[Link](https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm)

# Watch
Express Middleware Explained
[Link](https://www.youtube.com/watch?v=9HOem0amlyg)

# Skim
Using Express Routing;
[Link](https://expressjs.com/en/guide/routing.html)

SuperTest
[Link](https://github.com/visionmedia/supertest)

# Bookmark
Express Middleware List
[Link](https://expressjs.com/en/resources/middleware.html)

HTTP Status Codes
[Link](https://www.restapitutorial.com/httpstatuscodes.html)