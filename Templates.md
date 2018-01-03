## Overview

Typically Web applications that deliver dynamic content in Web pages use templates, 
which are incomplete HTML documents that contain placeholders for data to be inserted.

The server you developed for the login assignment uses a template 
to generate the application home page,
the page that shows the user's color preference.
It's a template because the color choice is inserted into the HTML doc
for each request based on the color choice stored in the session objects.

The HTML code for the home page of the login app is embedded in the server source code.
However, HTML templates are normally stored in the file system and loaded when the
server starts or as needed to satisfy incoming requests.
In this assignment, you will move the home page template code into the file system
and convert color.html to a template so that the current color choice can be shown
to the users when they load the page.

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
const html = homeTemplate.replace('#color#', session.color);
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
  switch (session.color) {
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

---

CONTINUE FROM HERE

Here is the main.js file for my solution.

~~~
const http        = require('http');
const st          = require('st');
const querystring = require('querystring');
const sessions    = require('./sessions.js');

const port = 8000;

var mount = st({
	path: 'public/'
});

const server = http.createServer((req, res) => { 
  let session = sessions.getSession(req, res);
  if (req.url === '/logout') {
    session.loggedIn = false;
    sendLoginForm(res);
  } else if (req.url === '/login') {
    handleLogin(req, res, session);
  } else if (!session.loggedIn) {
    sendLoginForm(res);
  } else if (req.url === '/buttonclick') {
    handleButtonClick(res, session);
  } else if (req.url === '/') {
    sendHomePage(res, session);
  } else {
    mount(req, res);
  }
});

server.listen(port, () => {
  console.log(`Server running at http://localhost:${port}/`);
});

function sendLoginForm(res) {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/html');
  res.end(
    '<form action="./login" method="post">'                           +
    '  username: '                                                    +
    '  <input type="text" name="username" size="32" value="fred" />'  +
    '  <br> '                                                         +
    '  password: '                                                    +
    '  <input type="text" name="password" size="32" value="1234" />'  +
    '  <br> '                                                         +
    '  <input type="submit" value="Login" />'                         +
    '</form>'
  );
}

function handleLogin(req, res, session) {
  let body = '';
  req.on('data', (chunk) => {
    body += chunk;
  });
  req.on('end', () => {
    let form = querystring.parse(body);
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/plain');
    if (form.username === 'fred' && form.password === '1234') {
      session.loggedIn = true;
      res.statusCode = 301;
      res.setHeader('Location', '/');
      res.end();
    } else {
      session.loggedIn = false;
      res.end();
    }
  });
}

function sendHomePage(res, session) {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/html');
  res.end(
    '<link rel="stylesheet" href="styles.css">'           +
    '<p>Button clicks: ' + session.buttonClicks + '</p>'  +
    '<form action="./buttonclick" method="post">'         +
    '  <input type="submit" value="Click me" />'          +
    '</form>'                                             +
    '<form action="./logout" method="post">'              +
    '  <input type="submit" value="Logout" />'            +
    '</form>'
  );
}

function handleButtonClick(res, session) {
  ++session.buttonClicks;
  res.statusCode = 301;
  res.setHeader('Location', '/');
  res.end();
}
~~~

__problem 1__

Instead of including the HTML templates directly in the source code, 
read them from the file system when the server starts up.

__problem 2__

Convert the login form to a template.
Include a placeholder in the login form template to include
messages to the user.
When the user supplies an incorrect username and password pair,
include the message _Bad username or password_ with the login form.

Fully test your implementation to verify correctness.

## Submission

Send an email to the TA and instructor with the following subject line.

__405: templates assignment__

Include your name and the link to your repository in the email.
