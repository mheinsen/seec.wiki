## Dependencies

SeeC has a number of external dependencies, namely:
* [LLVM](http://www.llvm.org/)
* [seec-clang](https://github.com/mheinsen/seec-clang) (a slightly modified version of [Clang](http://clang.llvm.org/))
* [ICU](http://site.icu-project.org/)
* [wxWidgets](http://www.wxwidgets.org/) As of this writing, we're building SeeC with wxWidgets SVN, but we will stabilise after the next wxWidgets release.
* [Graphviz](http://www.graphviz.org/)


## Getting LLVM with SeeC-Clang


## Building LLVM with SeeC-Clang

When building the LLVM libraries with SeeC-Clang, we need to enable C++11 and we can disable some of the functionality that we don't use. We also install to a custom location, so that the LLVM+SeeC-Clang installation doesn't interfere with existing LLVM+Clang installations:

`$ path/to/llvm+seec-clang/configure`
`--enable-cxx11`
`--disable-clang-arcmt`
`--disable-clang-static-analyzer`
`--disable-clang-rewriter`
`--disable-jit`
`--prefix=path/to/llvm+seec-clang/install`

For Mac OS X, we'll need to compile with Clang (this should be the default), and use libc++ to support C++11:

`$ path/to/llvm+seec-clang/configure`
`--enable-cxx11`
`--disable-clang-arcmt`
`--disable-clang-static-analyzer`
`--disable-clang-rewriter`
`--disable-jit`
`--prefix=path/to/llvm+seec-clang/install`

`$ CXXFLAGS="-std=c++11 -stdlib=libc++"`
`LDFLAGS="-stdlib=libc++"`
`make`


## Building ICU

Linux: Depending on your distribution, you should be able to get ICU development packages.
Mac OS X: We'll need to build ICU from source. Get the source from the [ICU site](http://site.icu-project.org/download), extract it to wherever you would like to build ICU, then:

`$ cd icu/source`  
`$ chmod +x runConfigureICU configure install-sh`  
`$ ./runConfigureICU MacOSX --enable-static --disable-shared`  
`$ make`  
`$ sudo make install`

This should install ICU to `/usr/local`.


## Building wxWidgets

If you have a wxWidgets source package (available from the [wxWidgets site](http://www.wxwidgets.org/)) that you need to build for use with SeeC, we can disable building shared libraries (because we statically link to wxWidgets). You must enable webview as it is used by seec-trace-view. If you are building SeeC with debugging enabled (this is the default for now), then you must also enable debugging for wxWidgets. We do this by running configure with the following options:

`$ path/to/wxWidgets/configure`
`--disable-shared`
`--enable-debug`
`--enable-webview`
`--prefix=path/to/wxWidgets/install`

For Mac OS X, we also need to specify that we want the build to use Cocoa, and to build using Clang in C++11 mode with libc++. Furthermore, the Cocoa implementation of wxWidgets uses RTTI (regardless of build), so we must build with RTTI enabled. That results in this:

`$ CC="clang"`
`CXX="clang++"`
`CXXFLAGS="-std=c++11 -stdlib=libc++"`
`OBJCXXFLAGS="-std=c++11 -stdlib=libc++"`
`LDFLAGS="-stdlib=libc++"`
`/path/to/wxWidgets/configure`
`--with-osx_cocoa`
`--with-macosx-version-min=10.7`
`--disable-shared`
`--enable-debug`
`--enable-webview`
`--prefix=/path/to/install/wxWidgets`


## CMake

SeeC uses CMake to create build files. The CMake system needs to be given the location of SeeC's required libraries, currently this is done by providing paths to the install locations of the libraries. If no path is provided then the build script will look in a default location (typically /usr/local or /usr).

`$ cmake`
`-DLLVM_INSTALL=/path/to/llvm+seec-clang/install`
`-DICU_INSTALL=/path/to/icu/install`
`-DWX_INSTALL=/path/to/wx/install`
`-DGV_INSTALL=/path/to/graphviz/install`
`/path/to/seec`

On Mac OS X, we must build with Clang and libc++, because of the C++11 features used by SeeC. Since XCode 4.4.1, the version of Clang distributed with XCode is capable of compiling SeeC. Make sure the "Command Line Tools" component is installed (in XCode's Preferences -> Downloads), and then setup the build like so:

`$ cmake`
`-DCMAKE_CXX_FLAGS="-std=c++11 -stdlib=libc++"`
`-DCMAKE_EXE_LINKER_FLAGS="-stdlib=libc++"`
`-DCMAKE_SHARED_LINKER_FLAGS="-stdlib=libc++"`
`-DLLVM_INSTALL=/path/to/llvm+seec-clang`
`-DICU_INSTALL=/path/to/icu`
`-DWX_INSTALL=/path/to/wxWidgets`
`-DGV_INSTALL=/path/to/graphviz/install`
`/path/to/seec/src`