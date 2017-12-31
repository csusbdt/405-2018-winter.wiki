## Overview

The purpose of this activity is to understand HTML form data submission.

## Instructions

Read the following:

* [Introduction to the server side](https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Introduction)
* [Sending form data](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data) to get an overview of the process.

Use the server you developed for the [Static server](Static server) assignment as a foundation for doing this assignment.

Add a file to the public folder that contains the following form.

~~~
<form method="POST" action="/test">
  <input type="text" size="30" name="firstname" /> <br>
  <input type="text" size="30" name="lastname" />  <br>
  <input type="submit" value="Submit" />
</form>
~~~

Add code to your server so that when it receives requests for `/test`,
it returns an HTML document that says _Hello, [firstname] [lastname]_,
where _[firstname]_ is replaced by the first name entered into the form
and _[lastname]_ is replaced by the last name entered into the form.




To solve this problem, you will need to use the Node.js documentation.
In particular, you will need to study [http.IncomingMessage](https://nodejs.org/dist/latest-v9.x/docs/api/http.html#http_class_http_incomingmessage).

Note that IncomingMessage implements the [stream.Readable](https://nodejs.org/dist/latest-v9.x/docs/api/stream.html#stream_class_stream_readable) interface.
This means you can access the message data by listening to the `data` event.

~~~
req.on('data', (chunk) => {
  console.log(chunk.toString());
});
~~~

__Tip:__ Make sure you turn off browser caching when testing your application
so that you are not using stale data.

Observe the _Content-type_ header in the request message.
My browser sets this to `application/x-www-form-urlencoded`.
However, other content types are supported.  See [MDN on the HTTP Post method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST).

Use the [querystring](https://nodejs.org/dist/latest-v9.x/docs/api/querystring.html)
module to parse the form data and use the result to create a response 
that says "Hello, _firstname_ _lastname_" to the user.

Extend the form to include examples of the following elements:

* text box
* password
* select (from a drop down list)
* checkboxes
* radio buttons
* textarea

When the user submits the form, the server should parse the form data
and return a Web page to the browser that shows the data values submitted through the form.
For example, suppose you include the following checkboxes in the form:

Flavors:  
[ ] chocolate  
[x] vanilla  
[x] strawberry  

When the user submits the form, the server replies with something like the following:

~~~
Flavors checked: vanilla strawberry
~~~

For each form element you test, make sure that you display the user choices,
similar to the above.

For a brief overview, see [HTML form examples](http://www.html.am/html-codes/forms/).

## Submission

Place files in a folder named _forms_.
After pushing to your remote repository, send an email to the TA and instructor with the following subject line.

__405: forms assignment__

Include your name and the link to your repository in the email.

