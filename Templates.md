## Overview

Typically Web applications that deliver dynamic content in Web pages use templates, 
which are incomplete HTML documents that contain placeholders for data to be inserted.
In this assignment, you will extend the functionality of the login app 
with the use of HTML templates.

## Instructions

Extend the login app so that the logged in user sees the number of times he successfully logged in
and unsuccessfully attempted to log in.

Construct an HTML template that includes placeholder information to insert the number of 
successful and unsuccessful login attempts.

__problem 1__

Instead of including the HTML templates directly in the source code, 
read them from the file system when the server starts up.

__problem 2__

Convert the login form to a template.
Include a placeholder in the login form template to include
a messages to the user.
When the user supplies an incorrect username and password pair,
include the message _Bad username or password_ with the login form.
