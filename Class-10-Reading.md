# Read
## Read Basic Auth
[link](https://en.wikipedia.org/wiki/Basic_access_authentication)
In the context of an HTTP transaction, basic access authentication is a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request. In basic HTTP authentication, a request contains a header field in the form of Authorization: Basic <credentials>, where credentials is the base64 encoding of id and password joined by a single colon :.

## Read Intro to JWT
[link](https://jwt.io/introduction/)

In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:

Header
Payload
Signature
Therefore, a JWT typically looks like the following.

`xxxxx.yyyyy.zzzzz`

## Read OWASP Auth CheatSheet
[link](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

* Authentication is the process of verifying that an individual, entity or website is who it claims to be. Authentication in the context of web applications is commonly performed by submitting a username or ID and one or more items of private information that only a given user should know.

* Session Management is a process by which a server maintains the state of an entity interacting with it. This is required for a server to remember how to react to subsequent requests throughout a transaction. Sessions are maintained on the server by a session identifier which can be passed back and forward between the client and server when transmitting and receiving requests. Sessions should be unique per user and computationally very difficult to predict.

# Bookmark
## bcrypt docs
[link](https://www.npmjs.com/package/bcrypt)
## jsonwebtoken docs
[link](https://www.npmjs.com/package/jsonwebtoken)