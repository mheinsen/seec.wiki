This document describes SeeC's trace viewer, which is used to view *execution trace* files. An execution trace file is produced when executing a program that was compiled with `seec-cc` (for more information see [Compiling and executing programs](Compiling-and-executing-programs)).


## Moving forwards and backwards

An *execution trace* contains a record of your program's execution. SeeC's trace viewer shows us a single state at any given time, but allows us to move both forwards (simulating the original execution) and backwards ("rewinding"). Basic movement is performed by the backwards and forwards arrows at the top of the trace viewer:
* Move backward to the beginning of the trace.
* Move backward to the previously completed statement.
* Move backward a single step.
* Move forward a single step.
* Move forward to the next completed statement.
* Move forward to the end of the trace.

If a runtime error was detected during a program's execution then the process is terminated, thus the runtime error will be at the end of the trace. We can move forward to the end of the trace, examine the runtime error, and then move backwards to review the events that contributed to the error. The ability to move backwards is sometimes referred to as "reverse debugging".


## The source code window

This window shows the source code of your program. Each source code file has its own tab: when the state is moved, the *active* source code file's tab is automatically selected, and the file is scrolled to show the *currently active expression*. The currently active expression is underlined by a yellow line. If the expression produced a value, then it will be shown beneath the expression.


## The explanation window

This window shows an explanation of the *currently active expression*. This currently active expression is highlighted in other windows in yellow (e.g. the source code window and the evaluation tree window). Note that the explanation refers only to the part of the expression that is currently active. For example, in the expression `a + (b * c)` if the `+` operator is active then the explanation will only refer to the `+` operator: the `*` operator would not be described. Moving forwards or backwards by single steps will change the active part of the expression, allowing you to view related explanations.

The explanation text may contain sections underlined in blue. These sections are interactive in some fashion: they might refer to a statement or declaration in the source code, in which case moving the mouse over them will cause the statement or declaration to be highlighted; or they might be a link to a webpage containing more information, in which case clicking on them will attempt to open the webpage in your default browser.


## The graph window


## The evaluation tree window


## The FILE streams window

This windows shows data that the program has written to FILE streams, including `stdout` and `stderr`. You can move the mouse cursor over the text to see individual writes (the write that contains the text under the mouse cursor will be surrounded by a magenta rectangle). If you right-click on some text then you will be given the option to rewind to the point at which that text was written. Thus if you observe some output that appears to be faulty, you can quickly rewind the execution trace to the point at which that output was produced.
