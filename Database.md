## Overview

The purpose of this assignment is to learn how to store application data in a database.

## Instructions

Create a new folder named _db_ to hold the files and folders comprising this assignment.
Copy the files and folders from the [[Templates]] assignment to use as a starting point.

Modify the app so that it stores 
user credentials and color choice in a PostgreSQL database
but do not store sessions in the database.
Therefore, color choices will persist between restarts of the server but
session ids will be lost.
First, create the database with the name __db__.

~~~
createdb db
~~~

For the next step, create a program in file named _createdb.js_ 
to create a database table and insert sample data.
Refer to the [[Pg]] assignment for details on how to do this.
You should create a table named __users__ with the following structure.

~~~
create table users (
  username varchar(255) primary key,
  password varchar(255) not null,
  color char(6)
);
~~~

__db.js__

Do not put database access code directly in server.js.
Instead, create a Node.js module file named _db.js_ and export the functions you need in server.js.
If you don't know what a Node.js module is, then read [Node.js Modules](https://nodejs.org/api/modules.html).

Here are the functions I recommend that you export from the db module.

~~~
getUser(username, password, cb)
getUserColor(username, cb)
setUserColor(username, color, cb)
~~~

The _getUser_ function takes a username, password and a callback.
If the function can not find a user with the given username and password,
then it returns null, otherwise it returns an object containing the user data.

The _getUserColor_ function takes a username and a callback.
If the function can not find the given user,
then is passes `null` to the callback.
If the function finds the given user, it passes the color string to the callback.

The _setUserColor_ function takes a username, a color string and a callback.
If the function can not find the given user, it does not modify the database in any way
and simply calls the callback with no arguments.
If the function finds the given user, it changes the color field to the color value
passed into the function and also calls the callback with no arguments.

You need to implement the three functions described above.
Use the [[Pg]] assignment as a starting point to see how to do this.
The following is my implementation of _getUser_.

~~~
/*
The _getUser_ function takes a username, password and a callback.
If the function can not find a user with the given username and 
password, then it returns null, otherwise it returns an object 
containing the user data.
*/
function getUser(username, password, cb) {
  pool.connect((err, client, done) => {
    if (err) throw err;
    const q = "select color from users " +
              "where username=$1::text and password=$2::text";
    const params = [username, password];
    client.query(q, params, (err, result) => {
      done();
      if (err) {
        console.log(err.stack);
        cb(null);
      } else if (result.rows.length === 0) {
        cb(null);
      } else {
        let row = result.rows[0];
        cb({
          color: row['color']
        });
      }
    });
  });
}
~~~



CONTINUE FROM HERE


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