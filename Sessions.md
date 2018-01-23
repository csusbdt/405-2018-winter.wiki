## Overview

The purpose of this assignment is to learn how HTTP sessions work.

It is frequently the case that the server-side of a Web application needs to track users
so that after the first access to the application, subsequent requests are
associated with that user.  The collection of messages associated with a running browser instance is referred to as a _session_.

Sessions have been widely implemented using something called cookies.
A cookie is a string that server-side code sends to browsers in a _Set-cookie_ header
and that browsers subsequently return to originating servers in a _Cookie_ header.
So to understand sessions, you need to understand cookies.  Read [HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) for more details.

## Video

[optional discussion on this assignment](https://youtu.be/4ciHnyzm_fM)

The sessions implementation presented in this video is for illustration purposes only;
it is not production quality.
For a production server, you should probably use a session management module 
retrieved through npm such as _passport_.

## Instructions

Create a Web application that includes 3 radio buttons on a home page
that enable the user to select between 3 colors that are used for text in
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
exports.filter = filter;

let sessions = {};

function filter(req, res) {
  let sessionId = extractSessionId(req);
  if (sessionId === null || !sessions[sessionId]) {
    sessionId = createSessionId();
    setSessionCookie(res, sessionId);
    sessions[sessionId] = { color: 'FF0000' };
  }
  req.session = sessions[sessionId];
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

The above module exports a single function: `filter`.
The filter function will make sure that a session object exists and
is referenced by a prperty of the _req_ object named _session_.
If needed, the filter function will set the necessary set-cookie header in the response object
when a new session is created.

To access this functionality, you need to access the sessions module 
in your main server code as follows.

~~~
const sessions = require('./sessions');
~~~

You should call the filter function when requests some into the server so
that session objects are created for all connecting clients.

~~~
sessions.filter(req, res);
~~~

You can then use the session object through the req object
as shown in the following code example.

~~~
if (req.url === '/') {
  res.setHeader('Content-type', 'text/html');
  res.end(
    '<p style="color: #' + req.session.color + '">Hello</p>' +
    '<form action="/color" method="post" enctype="x-www-form-urlencode">' +
    '<input type="radio" name="color" value="FF0000" /> Red   <br>'       +
    '<input type="radio" name="color" value="00FF00" /> Green <br>'       +
    '<input type="radio" name="color" value="0000FF" /> Blue  <br>'       +
    '<input type="submit" value="Submit" />'                              +
    '</form>'
  );
}
~~~

Note that the above code includes a form for selecting one of three colors.
When the user submits the form, you can process it with something
like the following.

~~~
function handleColor(req, res) {
  let body = '';
  req.on('data', (chunk) => {
    body += chunk;
  });
  req.on('end', () => {
    const form = qs.parse(body);
    if (
      form.color !== 'FF0000' &&
      form.color !== '00FF00' &&   
      form.color !== '0000FF'
    ) {
      res.writeHead(400);
      res.end('Bad request');
    }
    req.session.color = form.color;
    res.writeHead(302, { 'Location': '/' });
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
