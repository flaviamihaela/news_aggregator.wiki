# Server side

1. Express

Node.js framework for building web applications and APIs. It provides routing, middleware support, and a structured way for handling requests and responses.

2. Dotenv

Loads environment variables from a .env file into process.env. This helps keep secret keys, database credentials, or any other configuration variables out of codebase.

3. Mongoose

Object Data Modeling (ODM) library for MongoDB. It provides a schema-based solution to model application data and includes tools for data validation, querying, and more.

4. cors

Middleware that enables Cross-Origin Resource Sharing. It lets you control and configure how your server responds to requests from different origins (domains).

5. helmet

A collection of security-related middleware functions for Express. It helps set various HTTP headers to secure your app against well-known web vulnerabilities.

6. morgan

An HTTP request logger middleware for Node.js. It logs information about each incoming request to the console or a file.

7. bcrypt

A library to help you hash passwords (and compare them later) securely. Commonly used for storing user credentials in a hashed (not plain text) format.

8. jsonwebtoken (jwt)

A library for creating and verifying JSON Web Tokens (JWT), typically used for authentication and authorization in applications.

9. cookie-parser

A middleware that parses cookies attached to the client request and populates req.cookies with an object keyed by cookie names. Useful for handling sessions and other cookie-based data.

10. axios

A promise-based HTTP client for both the browser and Node.js. It makes it easier to send HTTP requests, handle responses, and manage errors in an asynchronous, promise-based manner. It also includes convenient features like request/response interceptors and automatic JSON data transformation.

# Client side