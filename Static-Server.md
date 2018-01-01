## Overview

The purpose of this assignment is to learn one way to serve static content (files) from a Node.js program. We will use an npm module named _st_ to solve this problem.

## Instructions

Create a folder in your repository named _static_ to store the files for this assignment.
Inside the static folder create another folder named _public_ to hold the files that
will be made available to browsers on the public Internet.

Use npm to install the [st](https://github.com/isaacs/st) module.

~~~
npm install st 
~~~

The following code shows one way to use the st module to serve requests for files. 

~~~
const http = require('http');
const st = require('st');

const port = 8000;

var mount = st({
  path: 'public/',
  index: 'index.html'
});

const server = http.createServer((req, res) => {
  mount(req, res);
});

server.listen(port, () => {
        console.log(`Server running at http://localhost:${port}/`);
});
~~~

Place the above code in a file named _server.js_.

Add content to the public folder and go to http://localhost:8000/ to test that the server is working correctly.
In particular, create index.html and see that this file is served for the following 2 different URLs.
This is accomplished by including `index: 'index.html'` in the configuration object.

~~~
http://localhost:8000/
http://localhost:8000/index.html
~~~

Include an `img` element in one of your pages that refers to an image file in the public folder.  Test that browsers load and render the Web page as expected.

Use an external style sheet to style the web pages.

__problem 2__

Intercept requests for the path __/hi__ and return the following html instead of
letting st handle the request.

~~~
<div>You requested /hi.</div>
~~~

The `url` property of the `req` object passed into your request handler
provides the path requested by the user.
You can use this in an _if_ statement as follows.

~~~
if (req.url === '/hi') {
  // ...
}
~~~

Place your revised server code in a file named _server2.js__.

## Submission

Place assignment files and public folder in a folder named _static_ in your repository.
After pushing your code to your remote repository,
send an email to the TA and instructor with the following subject line.

__405: static assignment__

Include your name and the link to your repository in the email.
