## Overview

The purpose of this assignment is to learn how to access a PostgreSQL database from inside a Node.js program.

This activity involves the use of the pg module,
which you install using Node Package Manager (npm).

To complete this assignment, you will need to refer to the [documentation of the pg module](https://node-postgres.com/).

Create folder named _pg_ to contain the work you do on this assignment.

_Suggestion:_ Copy your app server code from the static assignment as a starting point.

## Instructions

We will use a Node.js module named _pg_ to issue commands to the database and receive their results.
Do the following to install the pg module.

    npm install pg

> The above command sometimes fails under Windows, displaying an error message with a path to a directory that ends with _AppData\npm_.  To fix the problem, run a terminal window as administrator and create the npm folder under AppData.  Then try the npm install command again.

Write a Node.js program to perform the same database operations that you accomplished in the [psql](psql) assignment with the script to create, populate and test a PostgreSQL database.

Test that the application is working correctly by visiting http://localhost:5000/ in a browser.

## Submission

Place files in a folder named _pg_.
After pushing to your remote repository, send an email to the TA and instructor with the following subject line.

__405: pg assignment__
