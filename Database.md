## Overview

The purpose of this assignment is to learn how to store application data in a database.

## Instructions

Modify the template app so that it stores user credentials and button click counts in a PostgreSQL database
but do not store sessions in the database.
Therefore, button click counts will persist between restarts of the server but
session ids will be lost.

Refer to the [[Pg]] assignment to connect to a PostgreSQL database.

Do not put database access code directly in main.js.
Instead, create a Node.js module file named _db.js_ and export the functions you need.
The db module is similar to the sessions module
so use the sessions module as an example.
Here are the functions I recommend that you export from the db module.

~~~
getUser(username, cb)
setUser(username, cb)
~~~

__problem__

Provide a means for the user to store a paragraph of information in the database,
which is displayed to the user on the home page and allows the user to modify the text.