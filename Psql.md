## Overview

The purpose of this assignment is to learn about relational databases and how to use a relational database called [PostgreSQL](http://www.postgresql.org).  See [How to pronounce PostgreSQL?](http://www.postgresql.org/files/postgresql.mp3)

## Video

In case this is useful to you, here is [an old presentation I gave on a similar assignment](http://youtu.be/mpuvMrbl6Sw).

## Setup

This assignment requires that you have access to a PostgreSQL database. 
Install PostgreSQL and start it.
How you do this depends on your operating system and maybe other factors.

__Under OS X ...__

Download [Postgres.app](https://postgresapp.com/) and copy it into your Applications folder.
Add the following export to ~/.bash_profile;
this will let you easily launch the command line tools inside a terminal window.

    export PATH="/Applications/Postgres.app/Contents/Versions/10/bin:$PATH"

Note that you may need to adjust the path given above to match the version of PostgreSQL
that you have.

Double click the Postgres.app to start it.
It will run in the background from that point.

__Under Windows ...__

Use the standard installer for Windows.
During installation and setup, select defaults when available.
Leave the username as <em>postgres</em> but you will need to pick a password.
The password is not critical, unless you plan to open up your database to the outside,
so set something easy to remember.
Do not run StackBuilder; uncheck this so it is not installed.

To run the PostgreSQL server, run the following from the command line.
Adjust the path to match the location of runpsql.bat in your system.

    "C:\Program Files\PostgreSQL\9.3\scripts\runpsql.bat"

Run the following script in terminal window to set up the environmental variables
to run PostgreSQL commands at the command line.
Adjust the path to match the location of pg_env.bat in your system.

    "C:\Program Files\PostgreSQL\9.3\pg_env.bat"

__In JB 359 ...__

~~~~
# Download source distribution of postgresql.
cd
git clone https://github.com/postgres/postgres.git postgres-src

# Build and install postgresql.
cd postgres-src
./configure --prefix=$HOME/postgres/
make
make install

# Create the server's data folder.
~/postgres/bin/initdb -D ~/postgres/data/

# Create the sql database (for the _sql_ assignment).
~/postgres/bin/createdb sql

# Start the postgres server.
~/postgres/bin/postgres -D ~/postgres/data/

# Run the command line client .
~/postgres/bin/psql -h localhost -d sql

# Shutdown the postres server.
~/postgres/bin/pg_ctl  -D ~/postgres/data/ stop 
~~~~

## Instructions

To become familiar with the SQL language, read [the PostgreSQL documentation](https://www.postgresql.org/docs/10/static/index.html).

Find and do a tutorial to learn the basics of SQL using the PostgreSQL database.
The tutorial in the PostgreSQL documentation may be sufficient.

The following are the SQL operations needed to complete the assignments in this course.
Make sure that you cover these operations in your research.

* create a table
* delete a table
* insert a new row in a table
* get a row of data using a primary key
* update a row in a table based on a primary key
* delete a row from a table using a primary key

Learn how to perform the above operations from within the psql command line client.
You may also find the following psql commands useful; these are not standard SQL but psql-specific.

~~~
\h [SQL command]  -- get help on a specific SQL command
\dt               -- list tables
\q                -- quit
~~~

Under Mac OS X and Linux, create a database called _sam_ as follows.

    createdb sam

Under Windows, do the following under the git bash shell, replacing _1234_ with your password.
    
    PGUSER="postgres" PGPASSWORD="1234" createdb sam

Create file _sam.sql_ that contains a script that demonstrates the 6 operations listed above.
You should be able to run this script as follows.

    psql -U postgres -d sam -f sam.sql

Here are my example commands for this exercise.

~~~
create table test (
        id varchar(255) primary key,
        x integer
);

insert into test values ('a', 1);
insert into test values ('b', 2);
insert into test values ('c', 3);

select * from test;

select * from test where id='b';

update test set x = 22 where id='b';

select * from test;

delete from test where id='b';

select * from test;
~~~

During testing you may want to delete the database to retry your script.
The following command shows how to delete the sam database.

~~~
dropdb sam
~~~

## Submission

Create a folder named _psql_ for this assignment.
When you have completed this assignment, you should have a single file in this folder
named _sam.sql_.
After your work is pushed into your remote repository,
send an email to the TA and instructor with the following subject line.

~~~
405: psql assignment
~~~

Include your name and the link to your repository in the email.
