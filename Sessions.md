## Overview

The purpose of this assignment is to learn how HTTP sessions work.

It is frequently the case that the server-side of a Web application needs to track users
so that after the first access to the application, subsequent requests are
associated with that user.  The collection of messages associated with a running browser instance is referred to as a _session_.

Sessions have been widely implemented using something called cookies.
A cookie is a string that server-side code sends to browsers in a _Set-cookie_ header
and that browsers subsequently return to originating servers in a _Cookie_ header.
So to understand sessions, you need to understand cookies.  Read [HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) for more details.

## Instructions

Create a Web application that includes 2 radio buttons on a home page
that enable the user to select between 2 colors that are used for text in
the home page.

The user's color choice should be maintained by the server so that
when the user reloads the page, the selected color is used.

Solve this problem using HTTP cookies and the Node.js API; 
do not use a third party module to set and get session cookies.
(Note: anything you get using _npm_ is a third party module.)

You can optionally use the following session handling module.
Place this in a file named _sessions.js_.
You should read about [Node.js Modules](https://nodejs.org/api/modules.html) 
to better understand this code
and to prepare for writing your own modules in the future.

~~~
exports.getSession = getSession;

let sessions = {};

function getSession(req, res) {
  let sessionId = extractSessionId(req);
  if (sessionId === null || !sessions[sessionId]) {
    sessionId = createSessionId();
    setSessionCookie(res, sessionId);
    sessions[sessionId] = {
      buttonClicks: 0
    };
  }
  return sessions[sessionId];
}

function extractSessionId(req) {
  if (!req.headers.cookie) return null;
  let i = req.headers.cookie.indexOf('sessionId=') + 'sessionId='.length;
  if (i == -1) return null;
  let c = req.headers.cookie.substr(i);
  let j = c.indexOf(';');
  if (j == -1) return c; 
  return '' + c.substr(0, i);
}

function createSessionId() {
  sessionId = '' + Math.random();
  return sessionId;
}

function setSessionCookie(res, sessionId) {
  let cookie = 'sessionId=' + sessionId;
  res.setHeader('Set-Cookie', [cookie]);
}
~~~

The above module exports a single function: `getSession`.
The getSessions function will always return a session object
and will set the necessary set-cookie header in the response object
when a new session is created.

To access this functionality, you need to access the sessions module 
in your main server code as follows.

~~~
const sessions = require('./sessions');
~~~

From this point, you can access session objects with the following.

~~~
let session = sessions.getSession(req, res);
~~~

One possible solution is to place the color picking form in a static file named _color.html_
and generate HTML for requests to the root resource sing something like the following.

~~~
    let session = sessions.getSession(req, res);
    if (session.color === undefined) session.color = '000000';
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/html');
    res.end(
      '<p style="color: #' + session.color + '">Hello</p>\n' +
      '<p><a href="color.html">Pick color</a></p>'
    );
~~~

When the user submits the form in color.html, you can process it with something
like the following.

~~~
function handleColor(req, res) {
  let body = ''; 
  req.on('data', (chunk) => {
    body += chunk;
  });
  req.on('end', () => {
    let form = qs.parse(body);
    let session = sessions.getSession(req, res);
    session.color = form.color;
    res.statusCode = 301;
    res.setHeader('Location', '/');
    res.end();
  });
}
~~~

After the color handler sets the chosen color in the session,
it redirects the browser back to the root location.

To test that sessions are working as intended, you should select a color,
observe the change and then reload the root page.
If the session is working correctly, your color choice will continue to be used.

## Submission

Place files in a folder named _sessions_.
After pushing to your remote repository, send an email to the TA and instructor with the following subject line.

__405: sessions assignment__

Include your name and the link to your repository in the email.
