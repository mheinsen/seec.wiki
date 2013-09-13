SeeC compilation can now be performed purely by using `seec-cc`. This depends on `seec-ld` being installed in the same location, but it will be invoked automatically by `seec-cc`. To compile your programs, simply substitute `seec-cc` for whichever C compiler you usually use (e.g. `gcc` or `clang`):

[[images/compile.png]]

The resulting executable, when run, will automatically check for runtime errors and will produce an execution trace. The execution traces are folders, typically named `p.PID.seectrace` where `PID` is the process ID of the process that was recorded. For example, in the below image the process ID was `3213` and the execution trace is a folder named `p.3213.seectrace`:

[[images/run.png]]

The execution trace can be opened using SeeC's graphical trace viewer.

If you are using SeeC on Mac OS X then the `.seectrace` folders should appear as bundles, which by default will open in SeeC's trace viewer (when double clicking on them in finder or when using the command line program `open`).

If you are using SeeC on Linux then you can open the trace viewer by looking inside the execution trace and opening the `.spt` file contained therein:  
[[images/linux-inside-trace.png]]  
You can also open the trace viewer from the command line:  
`seec-trace-view p.3152.seectrace`

