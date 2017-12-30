## Overview

The purpose of this assignment is to learn how Web browsers and servers communicate with the Hypertext Transport Protocol (HTTP).

## Reading

Read the following:

* [How does the Internet work?](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/How_does_the_Internet_work)
* [How the Web works](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/How_the_Web_works)
* [HTTP — an Application-Level Protocol](https://dev.opera.com/articles/http-basic-introduction/)
* [HTTP: Let’s GET It On!](https://dev.opera.com/articles/http-lets-get-it-on/)
* [HTTP: Response Codes](https://dev.opera.com/articles/http-response-codes/)
* [What HTTP response headers are required](https://stackoverflow.com/questions/4726515/what-http-response-headers-are-required)

Study the following code and use for a Web server program.

~~~
/*
This program listens to TCP socket connections on port 8000.
For each connecting client, the program prints the data it receives
and then returns an HTTP response message that contains the word
'hi' in an H1 element.

Assuming this file is named 'server.js', run the following 
from the command line to start the server.

    node server.js

To test, go to http://localhost:8000/ in a browser.
*/

const net = require('net');

const server = net.createServer();

/* 
   The following string is the HTTP response message returned
   to connecting clients (browsers).  The structure of an HTTP response
   message is as follows:
       status line
       general headers
       blank line
       message data
   In an HTTP response message, a blank line ends 
   the msg header and starts the msg body.
*/
var response = 
	"HTTP/1.1 200 OK"          + "\r\n" +   // status line
	"Content-length: 11"       + "\r\n" +   // general header
	"Content-type: text/html"  + "\r\n" +   // general header
	"\r\n" +                                // blank line
	"<h1>hi</h1>";                          // message body (11 bytes)

server.on('connection', (socket) => {
	console.log('Something connected to me.');
	socket.on('data', (data) => {
		console.log('Received from client:\n' + data);
		socket.end(response); // Send response and close connection.
	});
});

server.listen(8000, () => {
	console.log('Open the following URL in browser:');
	console.log('http://localhost:8000/');
});
~~~

## Instructions

Use Node.js to create a TCP client named _client.js_ that connects to the TCP server given above,
sends the following HTTP request message for the server's root resource ('/')
and prints the response message from the server.

~~~
GET / HTTP/1.1  \r\n
Host: localhost \r\n
\r\n
~~~

Note that in the client's HTTP request message above, 
the HTTP request line is terminated by a carriage return (\r) line feed (\n) combination.
Also note that a blank line follows the request line,
hence the additional carriage return line feed pair.

Use the Node.js net module to solve this problem;
do not use the http module.

You will need to read the Node.js documentation to solve this problem.
In particular, you will need to read about the [net module](https://nodejs.org/dist/latest-v9.x/docs/api/net.html).
One what to do this is by calling `net.createConnection(),` which returns a socket object.

To test your client program against the server program you'll need two terminal windows;
one to run the server and another to run the client.
Run the client as follows.

~~~
node client.js
~~~

## Submission

Create a folder in your repository named __http__ 
to store the files for this assignment (server.js and client.js).

After pushing your work into your remote repository,
send an email to the course TA and instructor with the following subject line.

__405: http assignment__
