SeeC compilation can now be performed purely by using `seec-cc`. This depends on `seec-ld` being installed in the same location, but it will be invoked automatically by `seec-cc`. To compile your programs, simply substitute `seec-cc` for whichever C compiler you usually use (e.g. `gcc` or `clang`):

`seec-cc -std=c99 -Wall -pedantic foo.c bar.c`

The resulting executable, when run, will automatically check for runtime errors and will produce an execution trace. The execution trace can be opened using `seec-trace-view`.