## Overview

Typically Web applications that deliver dynamic content in Web pages use templates, 
which are incomplete HTML documents that contain placeholders for data to be inserted.

The server you developed for the login assignment uses a template 
to generate the application home page,
which shows the user's color preference.
It's a template because the color choice is inserted into the HTML doc
for each request based on the color choice stored in the session objects.

The HTML code for the home page of the login app is embedded in the server source code.
However, HTML templates are normally stored in the file system and loaded when the
server starts or as needed to satisfy incoming requests.
In this assignment, you will move the home page template code into the file system.
You will also convert the color choosing html into a template
so that the current color choice is shown by a preselected radio button.

## Video

[optional video](https://youtu.be/JwB110KL02c)

## Instructions

Create a new folder named _templates_ to hold the files and folders comprising this assignment.
Copy the files and folders from the [[Login]] assignment to use as a starting point.

Create a folder named _views_ to store the two template files that we will create.

We will use the readFileSync function of the 
[Node.js File System module](https://nodejs.org/api/fs.html).
For this reason, we need to _require_ the module as follows.

~~~
const fs = require('fs');
~~~

The following code shows how to load the contents of the 2 template
files as strings.

~~~
const homeTemplate = fs.readFileSync('views/home.html', 'utf8');
const colorTemplate = fs.readFileSync('views/color.html', 'utf8');
~~~

The following shows one possibility for _home.html_.

~~~
<p style="color: ##color#">Hello</p>

<p>
  <a href="color.html">Pick color</a>
</p>

<form action="/logout" method="post">
  <input type="submit" value="Logout" />
</form>
~~~

In this template the string `#color#` is a placeholder for a hexadecimal color value.
When this file is requested, you can accomplish this replacement as follows.

~~~
const html = homeTemplate.replace('#color#', req.session.color);
~~~

The following shows a possible _color.html_.

~~~
<form method="POST" action="/color">
  <input type="radio" name="color" value="FF0000" #red#  > Red   <br>
  <input type="radio" name="color" value="00FF00" #green#> Green <br>
  <input type="radio" name="color" value="0000FF" #blue# > Blue  <br>
  <br>
  <input type="submit" value="Submit" />
</form>
~~~

When session.color is _FF0000_ we should replace `#red#` with `checked` and replace
`#green#` and `#blue#` with an empty string `       `.
When the browser loads this page, it will show the red button as selected.
Similar logic should be used when session.color is _00FF00_ and _0000FF_.
The following code shows one way to accomplish this.

~~~
  var html;
  switch (req.session.color) {
    case 'FF0000':
      html = colorTemplate.replace('#red#'   , 'checked');
      html = html         .replace('#green#' , '       ');
      html = html         .replace('#blue#'  , '       ');
      break;
    case '00FF00':
      html = colorTemplate.replace('#red#'   , '       ');
      html = html         .replace('#green#' , 'checked');
      html = html         .replace('#blue#'  , '       ');
      break;
    case '0000FF':
      html = colorTemplate.replace('#red#'   , '       ');
      html = html         .replace('#green#' , '       ');
      html = html         .replace('#blue#'  , 'checked');
      break;
    default:
      html = colorTemplate.replace('#red#'   , '       ');
      html = html         .replace('#green#' , '       ');
      html = html         .replace('#blue#'  , '       ');
      break;
  }
~~~

__problem__

Convert the login form to a template.
Include a placeholder in the login template to include
messages to the user.
When the user supplies an incorrect username and password pair,
include the message _Bad username or password_ with the login form.

Fully test your implementation to verify correctness.

## Submission

Send an email to the TA and instructor with the following subject line.

__405: templates assignment__

Include your name and the link to your repository in the email.
