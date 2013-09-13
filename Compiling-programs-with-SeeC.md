SeeC compilation can now be performed purely by using `seec-cc`. This depends on `seec-ld` being installed in the same location, but it will be invoked automatically by `seec-cc`. To compile your programs, simply substitute `seec-cc` for whichever C compiler you usually use (e.g. `gcc` or `clang`):

[[images/compile.png]]

The resulting executable, when run, will automatically check for runtime errors and will produce an execution trace. The execution traces are folders, typically named `p.PID.seectrace` where `PID` is the process ID of the process that was recorded. For example, in the below image the process ID was `3213` and the execution trace is a folder named `p.3213.seectrace`:

[[images/run.png]]

The execution trace can be opened using `seec-trace-view`:

`seec-trace-view p.3152.seectrace`
