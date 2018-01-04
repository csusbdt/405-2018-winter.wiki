## Overview

The purpose of this assignment is to become familiar
with the Node.js Web development framework named Express.

## References

* [Express](https://www.npmjs.com/package/express)
* [Express/Node introduction](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction)

## Instructions

Create a new folder named _express_ to hold the files and folders comprising this assignment.
Copy the files and folders from the [[Db]] assignment to use as a starting point.

Create a database named _express_ for use with this assignment.

Rewrite the app so that it relies on Express.  This involves at least three changes.

First, Express provides a way to organize the routing logic by calls to `app.get`, `app.post`, `app.use`, etc.
You should use this approach to call handlers for the different types of incoming requests.

Second, Express has static content middleware built-in,
so you should remove the _st_ module and use the static content serving feature in Express.

Third, Express has a method of supporting templates through a mechanism called a template engine.
Implement your own template engine and use it in the app.
See [Developing template engines for Express](http://expressjs.com/en/advanced/developing-template-engines.html)
for details.

Download and install the express module.

~~~
npm install express
~~~

In _server.js_ you'll need to _require_ the express module.

~~~
const express = require('express');
~~~

## Submission

Send an email to the TA and instructor with the following subject line.

__405: express assignment__

Include your name and the link to your repository in the email.
