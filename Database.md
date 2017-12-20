## Overview

The purpose of this assignment is to learn how to store application data in a database.

## Instructions

Modify the template app so that it stores user credentials and button click counts in a PostgreSQL database
but do not store sessions in the database.
Therefore, button click counts will persist between restarts of the server but
session ids will be lost.

Refer to the [[Pg]] assignment to connect to a PostgreSQL database.

__problem__

Provide a means for the user to store a paragraph of information in the database,
which is displayed to the user on the home page and allows the user to modify the text.