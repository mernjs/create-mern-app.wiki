## Types of Node.JS Middleware

**There are five types of middleware as follows**

* Application-level Middleware, 
* Router-level Middleware, 
* Built-level Middleware, 
* Error-handling Middleware, 
* Third-party Middleware

Learn all about middleware [click here](https://mindmajix.com/middleware-in-node-js#types-of-node-js-middleware)

## Express.JS middleware or framework

Express.js is a web application framework for Node.js that provides a set of features and tools for building web applications and APIs.

While middleware is a core concept of Express.js, it is more accurate to describe Express.js as a framework rather than simply middleware. Middleware is a function that sits between a server and a client, processing requests and responses. Express.js provides a set of built-in middleware functions, such as handling HTTP requests and responses, parsing request bodies, and serving static files.

## Express.JS library or framework

ExpressJS is a web framework for Node.js. It is often referred to as a "library" because it provides a set of functions and tools that developers can use to build web applications and APIs. However, it is more accurately described as a framework because it provides a complete set of tools and features that are necessary for building web applications, including routing, middleware, templating, error handling, and more.

Frameworks differ from libraries in that they provide a more comprehensive structure and architecture for building applications, while libraries typically provide specific functionality that can be incorporated into an application. ExpressJS is a complete framework that provides a high-level structure and set of conventions for building web applications, making it a popular choice for developers who want to build robust and scalable applications quickly and efficiently.

## How to call API using NodeJS.

To call an API using Node.js, you can use the built-in http or https modules or use a third-party library like axios or node-fetch. Here's a simple example using the built-in http module:

```js
const http = require('http');

const options = {
  hostname: 'api.example.com',
  path: '/endpoint',
  method: 'GET'
};

const req = http.request(options, res => {
  console.log(`statusCode: ${res.statusCode}`);

  res.on('data', d => {
    process.stdout.write(d);
  });
});

req.on('error', error => {
  console.error(error);
});

req.end();

```

If you are using a third-party library like `axios`

```js
const axios = require('axios');

axios.get('https://api.example.com/endpoint')
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error(error);
  });
  
```