## Dependencies

SeeC has a number of external dependencies, namely:
* [LLVM](http://www.llvm.org/)
* [seec-clang](https://github.com/mheinsen/seec-clang) (a slightly modified version of [Clang](http://clang.llvm.org/))
* [ICU](http://site.icu-project.org/)
* [wxWidgets](http://www.wxwidgets.org/) As of this writing, we're building SeeC with wxWidgets 2.9.4.


## Getting LLVM with SeeC-Clang


## Building LLVM with SeeC-Clang

When building the LLVM libraries with SeeC-Clang, we only require native compilation, so we configure the build to only enable the host target architecture. We also install to a custom location, so that the LLVM+SeeC-Clang installation doesn't interfere with existing LLVM+Clang installations:

`path/to/llvm+seec-clang/configure --enable-targets=host-only --prefix=path/to/llvm+seec-clang/install`

For Mac OS X, we'll need to compile with Clang (this should be the default), and use libc++ to support C++11:

`path/to/llvm+seec-clang/configure --enable-targets=host-only --prefix=path/to/llvm+seec-clang/install`
`CXXFLAGS="-std=c++0x -stdlib=libc++" LDFLAGS="-stdlib=libc++" make`


## Building ICU

Linux: Depending on your distribution, you should be able to get ICU development packages.
Mac OS X: We'll need to build ICU from source. Get the source from the [ICU site](http://site.icu-project.org/download), extract it to wherever you would like to build ICU, then:

`cd icu/source`

`chmod +x runConfigureICU configure install-sh`

`./runConfigureICU MacOSX`

`make`

`sudo make install`

This should install ICU to `/usr/local`.


## Building wxWidgets

If you have a wxWidgets source package (available from the [wxWidgets site](http://www.wxwidgets.org/)) that you need to build for use with SeeC, there are some configuration options that we use when building. SeeC doesn't use RTTI or exceptions, so we can disable these during the build. We also statically link against wxWidgets, so we can disable building shared libraries. We do this by running configure with the following options:

`path/to/wxWidgets/configure --disable-shared --enable-no_rtti --enable-no_exceptions --prefix=path/to/wxWidgets/install`

For Mac OS X, we also need to specify that we want the build to use Cocoa, and to build using Clang in C++11 mode with libc++. Furthermore, the Cocoa implementation of wxWidgets uses RTTI (regardless of build), so we must build with RTTI enabled. For now, that results in this (at least until XCode's Clang is updated enough that it can build SeeC with crashing):

`CC="/usr/local/bin/clang" CXX="/usr/local/bin/clang++" CXXFLAGS="-I/usr/lib/c++/v1 -std=c++0x -stdlib=libc++" OBJCXXFLAGS="-I/usr/lib/c++/v1 -std=c++0x -stdlib=libc++" LDFLAGS="-stdlib=libc++" ../../src/wxWidgets-2.9.4/configure --with-osx_cocoa --disable-shared --enable-no_exceptions --prefix=/Users/matthew/install/wxWidgets-2.9.4`


## CMake

SeeC uses CMake to create build files. The CMake system needs to be given the location of SeeC's required libraries, currently this is done by providing paths to the install locations of the libraries:
`cmake -DLLVM_INSTALL=/path/to/llvm+seec-clang/install -DICU_INSTALL=/path/to/icu/install /path/to/seec`

If CMake can't find wxWidgets, you can specify the location of the wx-config executable using `-DwxWidgets_CONFIG_EXECUTABLE=/path/to/wx-config`.

On Mac OS X, we must build with Clang and libc++, because of the C++11 features used by SeeC. As of this writing, the version of Clang distributed with XCode features a bug that prevents it from compiling SeeC, so we must use a version built from SVN. We put our built SVN Clang into /usr/local (you may need to change your PATH so that /usr/local is preferential to /usr), and create the SeeC makefiles like so:

`cmake -DCMAKE_C_COMPILER=/usr/local/bin/clang -DCMAKE_CXX_COMPILER=/usr/local/bin/clang++ -DCMAKE_CXX_FLAGS="-I/usr/lib/c++/v1 -std=c++0x -stdlib=libc++" -DCMAKE_EXE_LINKER_FLAGS="-stdlib=libc++" -DCMAKE_SHARED_LINKER_FLAGS="-stdlib=libc++" -DLLVM_INSTALL=/path/to/llvm+seec-clang/ -DICU_INSTALL=/path/to/icu -DwxWidgets_CONFIG_EXECUTABLE=/path/to/wx-config /path/to/seec/`