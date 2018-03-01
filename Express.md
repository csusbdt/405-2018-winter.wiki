## Overview

The purpose of this assignment is to become familiar
with the Node.js Web development framework named Express.

## References

* [Express](https://www.npmjs.com/package/express)
* [Express/Node introduction](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction)

## Video

[optional video](https://youtu.be/q27AEozfL1Q)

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

Another change you should make is to make use of the redirect function that
express adds to the response object `res`.

To get started, download and install the express module.

~~~
npm install express
~~~

__auth.js__

To simplify server.js, put the session management and authentication
code in a separate module named _auth.js_. Here is what I developed for this purpose:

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

const router = express.Router();

module.exports = router;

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

Notice that the auth module handles login and logout.
For this reason, we do not need these handlers in server.js.

__engine.js__

I put the template engine's implementation in its own module named _engine.js_.
The following implementation of engine.js works with our existing templates.

~~~
const fs   = require('fs');
const path = require('path');

const templates = []; 

fs.readdir('./views', (err, filenames) => {
  filenames = filenames.filter(filename => filename.endsWith('.html'));
  filenames.forEach((filename) => {
    let pathname = path.join(process.cwd(), 'views', filename);
    templates[pathname] = fs.readFileSync(pathname, 'utf8');
  });
});

module.exports = function(pathname, options, cb) {
  let template = templates[pathname];
  if (template === undefined) cb(Error());
  const params = options.params;
  const keys   = Object.keys(params);
  keys.forEach((key) => {
    template = template.replace('#' + key + '#', params[key]);
  });
  return cb(null, template);
};
~~~

__server.js__

In _server.js_ you'll need to _require_ the express module, auth module, and template engine module.

~~~
const express = require('express');
const auth    = require('./auth');
const engine  = require('./engine');
~~~

Create an instance of the Express app object.

~~~
const app = express();
~~~

Create an instance of the static content middleware.

~~~
const static = express.static('public');
~~~

Register the static content middleware followed by the authentication router.

~~~
app.use(static);
app.use(auth);
~~~

The above code sends all requests through the static content module before
applying session management and authentication logic.  This means that all
requests for files in the public folder are allowed for non-authenticated users.

If the path in an incoming request matches a file in the public folder, this file is
returned and no other processing is done.
If the path in the request does not match any file in the public folder,
then the above code sends the request to authentication router.
This order of operations results from registering the static content module
before registering the authentication router (_auth.router_).

We need to register our template engine with Express.
The argument 'html' in the following code tells Express that the template
files end with _.html_.

~~~
app.engine('html', engine);
~~~

Tell Express to look up templates in the views folder.

~~~
app.set('views', './views');
~~~

Tell Express how to process requests for the root path.

~~~
app.get('/', function(req, res) {
  const username = req.session.username;
  db.getUserColor(username, (color) => {
    const params =  { color: color };
    res.render('home.html', { params: params });
  });
});
~~~

Similar code needs to be written to handle requests for _color.html_.

In the above code, the _render_ function of the response object tells Express
to use the template engine to render _index.html_ from the views folder.
Note that the above code replaces _handleHomePage_ in the code in our previous assignment.

Make similar changes to handle requests for _color.html_.

To parse form submission from color.html, create an instance 
of the urlencoded parser built into express.

~~~
const urlencodedParser = express.urlencoded({ extended: false });
~~~

The following shows how to use `urlencodedParser` to parse color form submission requests for _/color_.

~~~
app.post('/color', urlencodedParser, (req, res) => {
  const username = req.session.username;
  const color = req.body.color;
  db.setUserColor(username, color, () => {
    res.redirect('/');
  }); 
});
~~~

Tell Express to start processing requests.

~~~
app.listen(port, () => {
  console.log(`Server running at http://localhost:${port}/`);
});
~~~

## Submission

Send an email to the TA and instructor with the following subject line.

__405: express assignment__

Include your name and the link to your repository in the email.
