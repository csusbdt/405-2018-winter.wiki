## Overview

The purpose of this assignment is to learn how to access a PostgreSQL database from inside a Node.js program.

This activity involves the use of the pg module,
which you install using Node Package Manager (npm).

To complete this assignment, you will need to refer to the [documentation of the pg module](https://node-postgres.com/).

Create folder named _pg_ to contain the work you do on this assignment.

## Video

I recorded a [long video](https://youtu.be/eMPZl4Te1t0) on this assignment.
The code is a bit confusing because we are working with asynchronous functions that take callback functions.
Viewing this video is optional -- only view if you are stuck and need help to move forward.

In the video I worked under OS X and did not set a password when I installed the Postgres server.
So in the video, I did not not need to provide a postgres server password.
However, installation of Postgres on Windows requires that the user specify a password.
So if you are working on Windows, you need to run your code as follows.

~~~
PGUSER="postgres" PGPASSWORD="1234" node createdb.js
~~~

In the above command, you need to replace _1234_ with the password that you set.

## Instructions

Create a database named _pg_ for this assignment.

~~~
createdb pg
~~~

We will use a Node.js module named _pg_ to issue commands to the database and receive their results.
Do the following to install the pg module.

    npm install pg

> The above command sometimes fails under Windows, displaying an error message with a path to a directory that ends with _AppData\npm_.  To fix the problem, run a terminal window as administrator and create the npm folder under AppData.  Then try the npm install command again.

Write a Node.js program named _createdb.js_ to perform the same database operations that you accomplished in the [psql](psql) assignment with the script to create, populate and test a PostgreSQL database.

You will need to load the pg module as follows.

~~~
const pg = require('pg');
~~~

The pg module determines database from environmental variable named `PGDATABASE`.
You can either set this in your environment when you run the program
or add this variable to `process.env` inside your program as follows.

~~~
process.env.PGDATABASE = 'pg';
~~~

If you set a password on the database, you will also need to provide this to the pg module through 
an environmental variable.  You can put the password directly in your code as follows.

~~~
process.env.PGUSER = 'postgres';
process.env.PGPASSWORD = '1234';  // replace 1234 with your password
~~~

To avoid putting your password in the code, you can alternatively
specify the password on the command line when you run the program.
The following shows how to do this.

~~~
PGUSER="postgres" PGPASSWORD="1234" node createdb.js
~~~

__pooling__

It's possible to create individual database connections
but in a production environment you should use a pool of
reusable connections.
A connection pool is advisable because it avoids repeating the work
needed to establish database connections and it allows
the application to service multiple clients at the same time.
The following code shows how to create a pool of database connections.

~~~
const pool = new pg.Pool();
~~~

The connection pool object is an event emitter.
The following code shows one way to respond to is the error event.

~~~
pool.on('error', (err, client) => {
  console.log(err.stack);
  process.exit(-1);
});
~~~

Other connection pool events are not needed for our purposes.

The following code shows how to acquire a database connection from the connection pool.
Notice that the process requires that a callback be passed to the _connect_ function of the
pool object because setting up a connection is a slow process.
When the callback runs, it passes the "client" connection as well as a done function
to _createTest_, which will create a table named _test_.

~~~
// Get a database connection for the pool.
pool.connect((err, client, done) => {
  if (err) throw err;
  createTest(client, done);
}); 
~~~

The _done_ function in the above code needs to be called after you are
finished with the connection in order to return the connection back into the pool of available connections.
In our test code this doesn't matter, but in application code
it is essential to call _done_ otherwise you will eventually exhaust the pool of connections
and clients will end up waiting forever for a connection to become available.

The following code is an implementation of the createTest function called above.

~~~
// Create table test.
function createTest(client, done) {
  const q = 'create table test (            ' +
            '  id varchar(255) primary key, ' +
            '  x integer                    ' +
            ')                              ';
  client.query(q, (err) => {
    if (err) throw err; else insertA(client, done);
  });
}
~~~

Similar to the connect function, the query function takes a callback
because executing SQL queries is relatively slow.
The callback is called when the SQL query completes;
and it is then that we call the next function _insertA_,
which will insert a user named __a__ in the test table.

The following code shows an implementation of _insertA_,
which simply calls insertB when its operation completes.
Notice that it calls _insertRow_ to do the actual insertion.

~~~
function insertA(client, done) {
  insertRow(client, 'a', 1, () => {
    insertB(client, done);
  });
}
~~~

The purpose of _insertRow_ is to provide a function that will insert specific values into the test table.

~~~
function insertRow(client, id, x, cb) { 
  client.query("insert into test values ($1::text, $2)", [id, x], (err) => {
    if (err) throw err; else cb();
  });
}
~~~

The function _insertRow_ inserts a new row into the test table 
with values _id_ and _x_.
Study the code to see how placeholders `$1::text` and `$2` are replaced
by _id_ and _x_ passed with an array.
The notation `::text` informs the query function that the value is a string
and so should appear within apostrophes.
To avoid SQL injection attacks, any apostrophes inside the string are escaped.

You'll need to provide an implementation of _insertB_ and any other functions needed to 
recreate the database operations you performed in the [[psql]] assignment.

Although it doesn't have any effect on the effects of running this program,
you should call the `done` function at the end in order to return the client
connection back to the pool.

Also, to make your program terminate normally,
you need to shutdown the connection pool as follows.

~~~
pool.end();
~~~

__problem 1__

Add the function _selectAll_ given below to your program (createdb.js)
and call it after inserting rows to display the results of an SQL select command to 
display the contents of the test table.

~~~
function selectAll(client, cb) {
  client.query("select * from test order by id", (err, result) => {
    if (err) throw err;
    result.rows.map((row, i) => {
      console.log('  ' + i + " " + row.id + ' ' + row.x);
    });
    cb();
  });
}
~~~

__problem 2__

Implement the following functions in createdb.js
and call them to test that they work.

~~~
function updateRow(client, id, x, cb) // set x for given id
function deleteRow(client, id, cb)    // delete row for given id
~~~

Call _selectAll_ to verify changes to the test table.

## Submission

Place files in a folder named _pg_.
After pushing to your remote repository, send an email to the TA and instructor with the following subject line.

__405: pg assignment__

Include your name and the link to your repository in the email.
