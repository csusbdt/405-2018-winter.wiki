Reference: [Node.js Debugger](https://nodejs.org/api/debugger.html)

To see how to debug, run the following:

    node inspect server.js

At the debugger prompt, use the following commands.

    Ctrl-C     to exit rpl session and exit program
    repl       start javascript command line interpreter
    next, n    execute next statement
    cont, c    continue until next breakpoint
    step, s    step in
    out, o     step out

See [Stepping and Breakpoints](https://nodejs.org/api/debugger.html#debugger_stepping).

You need to set breakpoints in the code with the following.

    debugger;
