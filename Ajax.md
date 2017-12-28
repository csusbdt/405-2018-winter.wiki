## Overview

The purpose of this assignment is to learn an alternative method of retrieving data from the server named _Ajax_.

## Reading

Read up to and including step 3 of [Ajax - Getting Started](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started).

Maybe include https://github.com/csusbdt/405-2015/wiki/JSON

## Extra Reading

An important topic not dealt with by the sample code in this course is
_cross-origin resource sharing (CORS)_.  A good explanation of this
is on the Mozilla Developer Network website at
[HTTP access control (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS).

## Instructions

Start by making a copy of the code developed in the [[Express]] assignment.

Place the following code in a file named _ajax.js_ in the static folder.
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
    // Opera Mini does not support XMLHttpRequest, which
    // is 2.8% of global requests according to caniuse.com.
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

Copy the express assignment code to the ajax folder and
reorganize the application so that it relies on a single HTML file named _index.html_.
Retrieve all user-specific data into index.html by using the `ajax` function defined in ajax.js.
All user-specific data such as username, password, and button click events should be
sent from the client to the server using the ajax function.


