## Overview

The purpose of this assignment is to learn how to store application data in a database.

## Video

<!-- [optional video covering this assignment](https://youtu.be/lT9iyrO6h4E) -->
Not yet available.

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
      done();
    });
  });
}
~~~

__design decision__

There are 2 possible ways to manage the color information for logged in users.
The first way is to store the color choice in the session object when the user logs in
and then for all subsequent requests get the color value from the session.
The second way is to retrieve the color choice from the database for each request.
The first way results in fewer interactions with the database, which is good because
database interactions consume resources.
However, getting the color from the session will result in a previous color choice being shown
when the user changes the color in a second browser instance.

To understand this issue better, imagine having the Amazon website open in your laptop and
your cell phone.  You add an item to the shopping cart in your phone and then try to
do the purchase on your laptop.  If the shopping cart is maintained in the session, then
the cart on the laptop will not contain the item added on the phone.
On the other hand, if the shopping cart is maintained in the database, then the contents of
the shopping carts will be the same between the laptop and the phone.

> __Principle:__ Maintaining information in session objects results in an app that is less
> synchronized between devices.

For the purpose of this assignment, retrieve the color choice from the database for each
request that needs it.

__problem__

Provide a means for the user to store a paragraph of information in the database,
which is displayed to the user on the home page and allows the user to modify the text.
You'll need to use the [html textarea element](http://www.html.am/html-codes/forms/html-textarea-code.cfm) for this.

## Submission

Send an email to the TA and instructor with the following subject line.

__405: db assignment__

Include your name and the link to your repository in the email.
