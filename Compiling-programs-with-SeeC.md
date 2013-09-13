SeeC compilation can now be performed purely by using `seec-cc`. This depends on `seec-ld` being installed in the same location, but it will be invoked automatically by `seec-cc`. To compile your programs, simply substitute `seec-cc` for whichever C compiler you usually use (e.g. `gcc` or `clang`):

`seec-cc -std=c99 -Wall -pedantic -o myprogram foo.c bar.c`

[[images/compile.png]]

The resulting executable, when run, will automatically check for runtime errors and will produce an execution trace. The execution trace is itself a folder, typically named `p.PID.seectrace` where `PID` is the process ID of the process that was recorded.

`./myprogram`
  -> `p.3152.seectrace`

[[images/run.png]]

The execution trace can be opened using `seec-trace-view`:

`seec-trace-view p.3152.seectrace`
