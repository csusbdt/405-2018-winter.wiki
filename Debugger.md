Reference: [Node.js Debugger](https://nodejs.org/api/debugger.html)

To see how to debug, run the following:

    node inspect server.js

At the debugger prompt, use the following commands.

    Ctrl-C  to exit rpl session and exit program
    repl    start javascript command line interpreter
    next    execute next statement
    cont    continue until next breakpoint

You need to set breakpoints in the code with the following.

    debugger;
