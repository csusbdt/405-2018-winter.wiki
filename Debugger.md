You might find the builtin [Node.js Debugger](https://nodejs.org/api/debugger.html)
to be helpful.

To start a node program with the debugger activated, run the following:

    node inspect server.js

At the debugger prompt, use the following commands.

    Ctrl-C     to exit rpl session and exit program
    repl       start javascript command line interpreter
    next, n    execute next statement
    cont, c    continue until next breakpoint
    step, s    step in
    out , o    step out

You can set breakpoints in the code with the following.

    debugger;

Or you can set breakpoints while the program is running.
See [Stepping and Breakpoints](https://nodejs.org/api/debugger.html#debugger_stepping).

When you run the program with _inspect_,
it starts you in a paused state.
So that normally you would enter 'c' to continue, which will allow execution to reach a breakpoint.
