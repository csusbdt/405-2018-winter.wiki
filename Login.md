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
To do this, simply check to see that the session object has a username property.
If the session does not contain _username_ as a property, 
then redirect to the login form.

~~~
if (!session.hasOwnProperty('username')) {
  redirectLoginPage(res);
}
~~~

If the user is logged in, then allow the request to get processed.
The following shows how you might service a request for the home page (located at /).

~~~
if (req.path === '/') {
  handleRootRequest(req, res);
  return;
}
~~~

If the request is for a file in the public folder, then just call `st.mount(req, res)`.

__/logout__

You need to provide a means for users to logout.
For this purpose, add the following HTML code 
to the application to render a logout button to the user.

~~~
<form method="POST" action="/logout">
  <input type="submit" value="Logout" />
</form>
~~~

When you receive a request for _/logout_, you need to do two things.
First, you delete the username property from the session object.

~~~
delete session.username;
~~~

Second, you redirect the browser to the login page.

~~~
redirectLoginPage(res);
~~~

After making these changes, test that the app works as expected.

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
