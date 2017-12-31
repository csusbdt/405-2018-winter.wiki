## Overview

The purpose of this assignment is to learn how to access a PostgreSQL database from inside a Node.js program.

This activity involves the use of the pg module,
which you install using Node Package Manager (npm).

To complete this assignment, you will need to refer to the [documentation of the pg module](https://node-postgres.com/).

Create folder named _pg_ to contain the work you do on this assignment.

## Instructions

We will use a Node.js module named _pg_ to issue commands to the database and receive their results.
Do the following to install the pg module.

    npm install pg

> The above command sometimes fails under Windows, displaying an error message with a path to a directory that ends with _AppData\npm_.  To fix the problem, run a terminal window as administrator and create the npm folder under AppData.  Then try the npm install command again.

Write a Node.js program to perform the same database operations that you accomplished in the [psql](psql) assignment with the script to create, populate and test a PostgreSQL database.

You will need to load the pg module as follows.

~~~
const pg = require('pg');
~~~

The pg module determines database from environmental variable named `PGDATABASE`.
You can either set this in your environment when you run the program
or add this variable to `process.env` inside your program as follows.

~~~
process.env.PGDATABASE = 'psql';
~~~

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

__CONTINUE FROM HERE__

## Submission

Place files in a folder named _pg_.
After pushing to your remote repository, send an email to the TA and instructor with the following subject line.

__405: pg assignment__
