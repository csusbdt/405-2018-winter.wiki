# THIS ASSIGNMENT NOT USED IN THIS COURSE

## Overview

The purpose of this assignment is to learn an alternative method of retrieving data from the server.
This method is referred to as _Ajax_.
It involves using the XMLHttpRequest object that browsers provide in their Javascript execution environments.
This object is used to send and receive HTTP messages with a Web application server.
When a Web page receives data this way, it usually results in a visual change in the browser window.
Maybe an item is added to a list, a message appears in a box, or any number of changes will result from
receipt of new information from the server.
These changes are accomplished by the Javascript code that receives the new data through the XMLHttpRequest object.
It does this by manipulating the HTML elements that specify of the Web page.
It can do things like add a new _div_ element that contains text or change the value assigned to a
CSS property.
The running Javascript code modifies the Web page through an API referred to as the Document Object Model (DOM).

In this assignment we will send all HTTP messages with the _post_ method and
transport all data in the form of a JSON encoded string representing a single Javascript object.

## Reading

Read up to and including step 3 of [Ajax - Getting Started](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started).

Become familiar with [JSON](http://www.json.org/).

An important topic not dealt with in this course is
_cross-origin resource sharing (CORS)_.  A good explanation of this
is on the Mozilla Developer Network website at
[HTTP access control (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS).

## Instructions

Start by making a copy of the code developed in the [[Express]] assignment.

Create a database named _ajax_ for this assignment.

Place the following code in a file named _ajax.js_ in the public folder.
Study and experiment with this code.

~~~
// ajax.js
//
// The following ajax function assumes that all data sent 
// and received is in the form of a json encoded object 
// sent using an http POST message.  If all ajax interactions
// in the app can abide by these restrictions, then this code 
// can be used on the client side for all Ajax interactions.
//
// params:
//    url     - serverside endpoint to submit request.
//    reqObj  - clientside data in the form of a single object
//              to be delivered to the server; can be null.
//    handler - callback function that takes a single object
//              received from the server.

function ajax(url, reqObj, handler) {
  var req = new XMLHttpRequest();
  if (!req) {
    alert('Browser not supported.'); 
    return;
  }

  // Define and set the XMLHttpRequest ready state handler function.
  req.onreadystatechange = function() {
    // Ignore intermediate states; wait until done.
    if (this.readyState !== XMLHttpRequest.DONE) {
      return;
    }

    // If response code is other than 200 then assume serverside error.
    if (this.status !== 200) {
      handler({ result: 'error', msg: 'Ajax error, status: ' + this.status});
      return;
    }

    // If server sent no data, then call handler with empty object.
    if (this.responseText.trim().length === 0) {
      handler({});
      return;
    }

    // Extract response object from JSON string and pass to callback.
    let respObj = null;
    try {
      respObj = JSON.parse(this.responseText);
    } catch(e) {
      handler({ 
        result: 'error', 
        msg: 'JSON.parse exception.\n' + this.responseText
      });
    }
    handler(respObj);
  };

  // Set the HTTP response message type to POST.
  req.open('POST', url);

  // Set the HTTP response message content type to JSON.
  req.setRequestHeader("Content-type", "application/json");

  // Convert the request object to a JSON string and send to server.
  req.send(JSON.stringify(reqObj));
}
~~~

Reorganize the application so that there are only 2 templates: login.html and index.html.
Move the color choosing form into index.html (and delete color.html).
When the user changes their color choice, use Ajax to display the color change 
and tell the server to update the database.
Do this without reloading index.html; use DOM and XMLHttpRequest instead.

## Submission

Send an email to the TA and instructor with the following subject line.

__405: ajax assignment__

Include your name and the link to your repository in the email.
