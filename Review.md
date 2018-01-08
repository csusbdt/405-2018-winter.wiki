## Overview

The purpose of this assignment is to make sure that you are ready to work on the assignments in this course.
In this course, you need working knowledge on the following topics,
which were covered in the prerequisite course _CSE 322 Web Page Programming_.

__HTML__

If you don't know the basics of HTML than you are not ready for this course.
If you are weak on HTML, then you'll need to read up on it.
Not too much time is needed for this.

__CSS__

CSS stands for cascading style sheets.
You need to know what CSS is and how to use it in a Web page.
However, you don't need mastery of the subject to complete this course.

__DOM__

The document object model (DOM) is
a term that refers to the application programming interface (API) available to Javascript running in a Web page.
I recommend that you review this simple [DOM Tutorial](https://dom-tutorials.appspot.com/).

Two DOM features used in this course are the following.

~~~
document.getElementById
element.innerHTML
element.style
~~~

__Javascript__

Javascript is the language browsers support to create dynamic Web pages.
In the form of Node.js, Javascript is also a server-side language that can be used
to implement Web applications.
One benefit of using Node.js is that developers of Web applications can work in a
single language in both Web servers and Web browsers.

The [Modern Javascript Tutorial](https://javascript.info/) is one possible resource you
can use to better understand Javascript.
You should also probably become familiar with the 
[MDN Javascript documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript).

Developing mastery of Javascript is essential for this course.
You may want to spend additional time to study Javascript.

## Video

* [youtube](https://youtu.be/-Trd296AmYU)

## Instructions

Create a folder in your repository named __review__ 
to store the files for this assignment.

Create a Web page that contains a button that when clicked 
toggles the visibility on and off of a div element with some content.

Do not use jQuery or any other third party library; use only the browser's native Javascript interface.

Javascript objects representing HTML elements have a 
[style attribute](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/style) that allows you to change
the CSS rules applied to the element.  With this you can change the visibility of an element as follows.

~~~
element.style.visibility = 'visible';
element.style.visibility = 'hidden';
~~~

After pushing your work into your remote repository,
send an email to the TA and instructor with the following subject line.

__405: review assignment__

Include your name and the link to your repository in the email.
