## Overview

The purpose of this assignment is to learn one way to serve static content (files) from a Node.js program. We will use an npm module named _st_ to solve this problem.

## Install

Use npm to install the [st](https://github.com/isaacs/st) module.

~~~
npm install st 
~~~

## HTTP server

Read [Anatomy of an HTTP Transaction](https://nodejs.org/en/docs/guides/anatomy-of-an-http-transaction/).

Read [the Synopsis page](http://nodejs.org/api/synopsis.html)
and do the experiment described in it.

To test your code, you should access a running instance of your server through a browser.

## Static content

The following code shows one way to use the st module to serve requests for files. 
Note that you need to put the files in a subfolder named _public_ or change the `path` to another folder name.

~~~
const http = require('http');
const st = require('st');

const port = 8000;

var mount = st({
        path: 'public/',
        index: 'index.html'
});

const server = http.createServer((req, res) => {
        if (req.url === '/hi') {
                res.statusCode = 200;
                res.setHeader('Content-Type', 'text/plain');
                res.end('Hello\n');
        } else {
                mount(req, res);
        }
});

server.listen(port, () => {
        console.log(`Server running at http://localhost:${port}/`);
});
~~~

__problem__

Add content to the public folder and got to http://localhost:8000/ to test that the server is working correctly.

Include an `img` element in one of your pages that refers to an image file in the public folder.  Test that browsers load and render the Web page as expected.

Use an external style sheet to style the web pages.
