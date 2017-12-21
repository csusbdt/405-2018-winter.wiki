## Overview

The purpose of this assignment is to learn how to implement user login.

## Instructions

Create a new folder named _login_ to hold the files and folders comprising this assignment.
Subsequent instructions assume you are working inside this folder.

Create a folder named _public_ to hold the application's static files.
In this folder, create _index.html_ that includes the following contents somewhere in the page.

~~~
<form method="POST" action="/logout">
  <input type="submit" value="Logout" />
</form>
~~~

The above HTML code will render to the user as a single button with the word _Logout_.

Create _sessions.js_ with the following contents.

~~~
exports.getSession = getSession;

let sessions = {};

function getSession(req, res) {
  let sessionId = extractSessionId(req);
  if (sessionId === null || !sessions[sessionId]) {
    sessionId = createSessionId();
    setSessionCookie(res, sessionId);
    sessions[sessionId] = {
      loggedIn: false
    };
  }
  return sessions[sessionId];
}

function extractSessionId(req) {
  if (!req.headers.cookie) return null;
  let i = req.headers.cookie.indexOf('sessionId=') + 'sessionId='.length;
  if (i == -1) return null;
  let c = req.headers.cookie.substr(i);
  let j = c.indexOf(';');
  if (j == -1) return c; 
  return '' + c.substr(0, i);
}

function createSessionId() {
  sessionId = '' + Math.random();
  return sessionId;
}

function setSessionCookie(res, sessionId) {
  let cookie = 'sessionId=' + sessionId;
  res.setHeader('Set-Cookie', [cookie]);
}
~~~

The file sessions.js is designed to be a Node.js module that
we _require_ in the main module.
It's purpose is to provide session management.

Create file _main.js_ with the following contents.

~~~
const http        = require('http');
const st          = require('st');
const querystring = require('querystring');
const sessions    = require('./sessions.js');

const port = 8000;

var mount = st({
	path: 'public/',
	index: 'index.html'
});

const server = http.createServer((req, res) => { 
  let session = sessions.getSession(req, res);
  if (req.url === '/logout') {
    session.loggedIn = false;
    sendLoginForm(res);
  } else if (req.url === '/login') {
    handleLogin(req, res, session);
  } else if (!session.loggedIn) {
    sendLoginForm(res);
  } else {
    mount(req, res);
  }
});

server.listen(port, () => {
  console.log(`Server running at http://localhost:${port}/`);
});

function sendLoginForm(res) {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/html');
  res.end(
    "<form action='./login' method='post'>"                           +
    "  username: "                                                    +
    "  <input type='text' name='username' size='32' value='fred' />"  +
    "  <br> "                                                         +
    "  password: "                                                    +
    "  <input type='text' name='password' size='32' value='1234' />"  +
    "  <br> "                                                         +
    "  <input type='submit' value='Login' />"                         +
    "</form>"
  );
}

function handleLogin(req, res, session) {
  let body = '';
  req.on('data', (chunk) => {
    body += chunk;
  });
  req.on('end', () => {
    let form = querystring.parse(body);
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/plain');
    if (form.username === 'fred' && form.password === '1234') {
      session.loggedIn = true;
      res.statusCode = 301;
      res.setHeader('Location', 'index.html');
      res.end();
    } else {
      session.loggedIn = false;
      res.end();
    }
  });
}
~~~

Assemble the above pieces into a simple Web application
that you start with Node as following.

~~~
node main
~~~

Test that the app works as expected.

__problem 1__

The above code logs out users by setting the _loggedIn_ property of session objects to false.
Your last job in this assignment is to modify the code so that logging out 
is accomplished by destroying the current session.
The process is more secure because it stops private data from leaking out of session objects 
to unauthenticated requests.
Your application should allow users to log in and log out any number of times without restarting the server.

Keep in mind that session objects should get created for all users,
whether they are logged in or not.  To detect whether a user is logged,
simply check that the session object has the username property set.

~~~
if (session.hasOwnProperty('username')) {
  // User is logged in.
} else {
  // User is not logged in.
}
~~~

__problem 2__

Add a property named `lastAccess` to session objects that records the last time the session object was accessed.
Use [Date.now()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) to obtain the current moment in milliseconds.

Use the lastAccess property to expire sessions that have not been accessed with 5000 milliseconds (5 seconds).
Check for expired sessions each time you create a new session.
Use [Array.prototype.filter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) to remove expired sessions from the `sessions` map.

Fully test your implementation to verify correctness.
