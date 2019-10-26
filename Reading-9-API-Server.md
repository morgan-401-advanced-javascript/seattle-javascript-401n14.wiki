# Reading: API Server

# Read
## express router.param() middleware
[Link](https://expressjs.com/en/4x/api.html#router.param)
Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function. Although name is technically optional, using this method without it is deprecated starting with Express v4.11.0 (see below).

The parameters of the callback function are:

req, the request object.
res, the response object.
next, indicating the next middleware function.
The value of the name parameter.
The name of the parameter.
Unlike app.param(), router.param() does not accept an array of route parameters.

For example, when :user is present in a route path, you may map user loading logic to automatically provide req.user to the route, or perform validations on the parameter input. 

## mongoose middleware
[Link](https://mongoosejs.com/docs/middleware.html)

# Skim and Bookmark

## mongoose subdocs
[Link](https://mongoosejs.com/docs/subdocs.html)

## mongoose populate virtuals
[Link](https://mongoosejs.com/docs/populate.html#populate-virtuals)