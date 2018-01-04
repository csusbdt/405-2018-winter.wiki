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

To simplify server.js, put the session management and authentication
code in a separate module named _auth.js_.  
Here is what I developed for this purpose:

~~~
/* 
This module exports an Express Router that manages sessions 
and login/logout. Requests from non-logged-in users are
redirected to the login page.

This module relies on username being in the session object
to indicate the state of being logged in.

This module places a reference to the session object in
the request object `req`.
*/

const express     = require('express');
const sessions    = require('./sessions.js');
const db          = require('./db.js');

const urlencodedParser = express.urlencoded({ extended: false });

let router = express.Router();
exports.router = router;

router.use(function(req, res, next) {
  req.session = sessions.getSession(req, res);
  next();
});

router.post('/login', urlencodedParser, function(req, res) {
  let username = req.body['username'];
  let password = req.body['password'];
  db.getUser(username, password, (user) => {
    if (user === null) {
      res.redirect('/login.html');
    } else {
      req.session.username = username;
      res.redirect('/');
    }
  });
});

router.post('/logout', function(req, res) {
  delete req.session.username;
  res.redirect('/login.html');
});

router.use(function(req, res, next) {
  if (req.session.hasOwnProperty('username')) {
    next();
  } else {
    res.redirect('/login.html');
  }
});
~~~

In _server.js_ you'll need to _require_ the auth module as well as the express module.

~~~
const auth    = require('./auth');
const express = require('express');
~~~

Create instances of the builtin express middleware in server.js.

~~~
// Express middleware:
const app        = express();
const static     = express.static('public');
~~~



## Submission

Send an email to the TA and instructor with the following subject line.

__405: express assignment__

Include your name and the link to your repository in the email.
