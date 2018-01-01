## Overview

The purpose of this assignment is to learn how to implement user login.
For this, you will extend the the code you developed for the [[Sessions]] assignment
so that only logged in users can access index.html.

## Instructions

Create a new folder named _login_ to hold the files and folders comprising this assignment.
Copy the files and folders from the [[Sessions]] assignment to use as a starting point.

We will use session objects to record whether a user is logged in or not.
For the purpose of this assignment, we will have one user with username _fred_ and password _1234_.
To facilitate testing, we pre-populate the login form with these values as follows.

__login.html__

~~~
<form action="/login" method="post">
  username: <input type="text" name="username" size="32" value="fred" />
  <br>
  password: <input type="text" name="password" size="32" value="1234" />
  <br>
  <input type="submit" value="Login" />
</form>
~~~

Place the above login form into a file named _login.html_ in the public folder.

__/login__

When a user submits this form, the browser sends the username and password entered by the user
to the server at path _/login_.

Add code to server.js to handle requests for /login.
This code should verify that the username is _fred_ and the password _1234_. 

If the username or password is correct,
then indicate the state of being logged in by placing the username in the session object
and then redirect the user to the application's home page.

~~~
// User submitted correct username and password.
session.username = form.username;
redirectHomePage(res);
~~~

> __Key design concept:__ The user is logged in if and only if the session object contains the username.

The following provides an implementation of _redirectHomePage_.

~~~
function redirectHomePage(res) {
  res.statusCode = 301;
  res.setHeader('Location', '/');
  res.end();
}
~~~

If the username or password is incorrect, then redirect the browser to the login page.
Write a function named _redirectLoginPage_ for this purpose.

__other requests__

If the user is not requesting or submitting the login form,
then before servicing the request, check to see if the user is logged in.
If the user is not logged in, then redirect the browser to the login form.

~~~
if (!loggedIn(req)) {
  redirectLoginPage(res);
}
~~~

Do this by checking to see if the session object is missing a property named _username_.
If the session does not contain such a property, then it means they are not logged in
so redirect the browser to the login form.

~~~~
if (!session.hasOwnProperty('username')) {
  // Redirect to login.html.
}
~~~

On the other hand, if the session contains a username property,
then it means they have already authenticated,
so allow their request to get processed.

~~~
if (req.path === '/') {
  handleRootRequest(req, res);
}
~~~



not requesting the login
Non-logged-in users will be redirected to this page.
Notice that the form action is set to `"/login"`.
You need to intercept requests for this path before checking to see if the user is logged in.
This will all

In the HTML that you return for root path requests (requests for '/'),
include the following contents form.

~~~
<form method="POST" action="/logout">
  <input type="submit" value="Logout" />
</form>
~~~

The above HTML code will render to the user as a single button with the word _Logout_.


TODO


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
