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

Create a Web application that includes 2 radio buttons on each page
that enable the user to select between 2 colors that are somehow used in
the Web pages in your app (such as being the color of text on the page).

The user's color choice should be maintained by the server so that
when the user reloads the page, the selected color is used.

Solve this problem using HTTP cookies and the Node.js API; 
do not use a third party module to set and get session cookies.
(Note: anything you get using _npm_ is a third party module.)

You can optionally use the following session handling module.
Place this in a file named _sessions.js_.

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


## Hint

This problem can take a while to solve.  To save you time, you can optionally use
the following code to extract a session id.

~~~
// Returns session id from the incoming HTTP message headers.
// Returns null if session id is not present.
function extractSessionId(req) {
  if (!req.headers.cookie) return null;
  let i = req.headers.cookie.indexOf('sessionId=') + 'sessionId='.length;
  if (i == -1) return null;
  let c = req.headers.cookie.substr(i);
  let j = c.indexOf(';');
  if (j == -1) return c;
  return '' + c.substr(0, i);
}
~~~

You can also use the following code to set session cookies.

~~~
function setSessionCookie(res, sessionId) {
  let cookie = 'sessionId=' + sessionId;
  res.setHeader('Set-Cookie', [cookie]);
}
~~~

## Submission

Place files in a folder named _sessions_.
After pushing to your remote repository, send an email to the TA and instructor with the following subject line.

__405: sessions assignment__

Include your name and the link to your repository in the email.
