## Overview

The purpose of this assignment is to learn how to store application data in a database.

## Instructions

Create a new folder named _database_ to hold the files and folders comprising this assignment.
Copy the files and folders from the [[Template]] assignment to use as a starting point.

Modify the app so that it stores 
user credentials and color choice in a PostgreSQL database
but do not store sessions in the database.
Therefore, color choices will persist between restarts of the server but
session ids will be lost.

Refer to the [[Pg]] assignment to connect to a PostgreSQL database.

Do not put database access code directly in main.js.
Instead, create a Node.js module file named _db.js_ and export the functions you need.
The db module is similar to the sessions module
so use the sessions module as an example.
Here are the functions I recommend that you export from the db module.

CONTINUE FROM HERE

~~~
getUser(username, password, cb)
saveButtonClick(username, cb)
~~~

I also recommend that you keep track of button clicks in the session object.
This will serve as a cache for the actual number of button clicks stored in the database.
As a result, there are two times that you access the database for button clicks:
when processing login form submission and when processing a button click event.

When you receive a login form submission, you should get a user object from the db module
for the submitted username and password.  This is done by calling `db.getUser(username, password, cb)`,
where username and password are the username and password strings submitted by the user and `cb`
is a callback function that db.getUser calls to pass a `user` object to the calling code.
The function db.getUser passes null to the callback if the username/password pair is not valid,
either because the username is not known or because the password does not match the password in the database.
Here is how this would look:

~~~
db.getUser(username, password, (user) => {
  if (user === null) {
    // Return login page with a message saying 'bad username or password'.
  } else {
    session.username     = user.username;
    session.buttonClicks = user.buttonClicks;
  }
});
~~~

The other time you interact with the database is when the user clicks the button.
In this case, increment the buttonClicks field in the database with the following SQL.

~~~
"update users set buttonClicks = buttonClicks + 1 where username = $1::text"
~~~

You also need to update the buttonClicks property of the session object.
To allow for the user to click the button from multiple browser tabs or multiple devices,
update the buttonClicks in the session with the value returned by the db.saveButtonClick.

~~~
db.saveButtonClick(username, (buttonClicks) => {
    session.buttonClicks = buttonClicks;
});
~~~

In addition to the update command above, you'll also need to 
run a select command to get the current number of button clicks.

~~~
"select buttonClicks from users where username = $1::text"
~~~

__problem__

Provide a means for the user to store a paragraph of information in the database,
which is displayed to the user on the home page and allows the user to modify the text.