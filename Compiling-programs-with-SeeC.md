Until we build a single tool to streamline the compilation and instrumentation process (possibly a modified Clang driver), each stage must be performed using separate tools.

Firstly, we compile the source code to and LLVM module, using SeeC-Clang so that a mapping back to the original source code is created (it will be stored in Metadata in the LLVM module):

`seec-clang-test program.c`

Next, we will instrument the module so that it calls the recording functions in the SeeC tracing runtime library:

`seec-instrument -S -o=instrumented.ll a.ll`

Finally, we compile the instrumented module into a binary, linking against the SeeC tracing runtime library (we'll also require threading and dynamic linking):

`clang++ instrumented.ll -L /usr/local/lib -l SeeCRuntimeTracer -rpath /usr/local/lib -l pthread -l dl`

On Mac OS X, we must ensure that libc++ is used:

`clang++ instrumented.ll -L /usr/local/lib -l SeeCRuntimeTracer -rpath /usr/local/lib -l pthread -l dl -std=c++11 -stdlib=libc++`

If we then run the resulting binary, it will produce a collection of files containing the trace data (all the file names will start with "st."), which we can view using seec-trace-print or seec-trace-view.