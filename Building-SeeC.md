## Dependencies

SeeC has a number of external dependencies, namely:
* [LLVM](http://www.llvm.org/) 3.4
* [SeeC-Clang](https://github.com/mheinsen/seec-clang) (a slightly modified version of [Clang](http://clang.llvm.org/)) 3.4
* [ICU](http://site.icu-project.org/)
* [wxWidgets](http://www.wxwidgets.org/) 3.0.0
* [Graphviz](http://www.graphviz.org/)


## Getting LLVM with SeeC-Clang

We are currently building with LLVM 3.4. You can directly download the [LLVM source code](http://llvm.org/releases/3.4/llvm-3.4.src.tar.gz) for this release. We are going to be building outside of the source tree, and installing LLVM and SeeC-Clang into an intermediate location so that we can use them when building SeeC, so we'll extract the LLVM source code into a subdirectory of our build area:

`buildpath/src/llvm-3.4.src`

Next we need to get the SeeC-Clang source code and place it in:

`buildpath/src/llvm-3.4.src/tools/clang`

The release for 3.4 is available on GitHub [here](https://github.com/mheinsen/seec-clang/tree/sc_release_34). You can download the branch as a ZIP or clone the repository using Git:

`$` `cd` `buildpath/src/llvm-3.4.src/tools`  
`$` `git` `clone` `https://github.com/mheinsen/seec-clang.git` `clang`  
`$` `git` `checkout` `sc_release_34`


## Building LLVM with SeeC-Clang

When building LLVM and SeeC-Clang we must enable C++11. We can also disable some functionality that SeeC doesn't require. We will install to a subdirectory of our build area, because the installation is only needed to build SeeC, and we don't want to interfere with any existing LLVM/Clang installations:

`$` `cd buildpath/build/llvm`

`$` `buildpath/src/llvm-3.4.src/configure`
`--enable-cxx11`
`--disable-clang-arcmt`
`--disable-clang-static-analyzer`
`--disable-jit`
`--enable-optimized`
`--prefix=buildpath/install/llvm`

`$` `make` `-j4` `ONLY_TOOLS="clang"`  
`$` `make` `install` `ONLY_TOOLS="clang"`

Under Mac OS X we need to compile with Clang (this should be the default) and use libc++ to support C++11:

`$` `CXXFLAGS="-std=c++11 -stdlib=libc++"` `LDFLAGS="-stdlib=libc++"` `make` `-j4` `ONLY_TOOLS="clang"`  
`$` `make` `install` `ONLY_TOOLS="clang"`


## Building ICU

If you're building on Linux then your distribution may offer prebuilt ICU development packages. Otherwise you will have to build from source.

If you're building on Mac OS X then you will have to build ICU from source. Get the source from the [ICU site](http://site.icu-project.org/download), extract it to wherever you would like to build ICU, then:

`$` `cd icu/source`  
`$` `chmod +x runConfigureICU configure install-sh`  
`$` `./runConfigureICU MacOSX --enable-static --disable-shared`  
`$` `make`  
`$` `sudo make install`

This should install ICU to `/usr/local`.


## Building wxWidgets

SeeC currently requires version 3.0.0 of the wxWidgets libraries. When configuring the build we must enable WebView, and we can disable shared libraries (SeeC statically links to wxWidgets). SeeC creates a shared library that statically links in some wxWidgets libraries, so we must compile with `-fPIC`. SeeC uses the C++ flags from the LLVM/Clang build, so we must ensure that wxWidgets is built with the same visibility settings: currently this means that we need to specify `-fvisibility-inlines-hidden`, but you can check that this matches your build of LLVM/Clang by running `llvm-config --cxxflags`.

`$` `cd` `buildpath/build/wxWidgets`  
`$` `buildpath/src/wxWidgets/configure` `--disable-shared` `--enable-webview` `--prefix=buildpath/install/wxWidgets` `CFLAGS="-fPIC"` `CXXFLAGS="-fPIC -fvisibility-inlines-hidden"`  
`$` `make` `-j4`  
`$` `make` `install`

For Mac OS X, we also need to specify that we want the build to use Cocoa, and to build using Clang in C++11 mode with libc++.

`$` `cd` `buildpath/build/wxWidgets`  
`$` `buildpath/src/wxWidgets/configure` `--with-osx_cocoa` `--with-macosx-version-min=10.7` `--disable-shared` `--enable-webview` `--prefix=buildpath/install/wxWidgets` `CC="clang"` `CXX="clang++"` `CXXFLAGS="-fPIC -std=c++11 -stdlib=libc++ -fvisibility-inlines-hidden"` `OBJCXXFLAGS="-fPIC -std=c++11 -stdlib=libc++ -fvisibility-inlines-hidden"` `LDFLAGS="-stdlib=libc++"`  
`$` `make` `-j4`  
`$` `make` `install`


## Getting SeeC

Currently there are no releases of SeeC's source code. We can get the source code by cloning the GitHub repository:

`$` `cd` `buildpath/src`  
`$` `git` `clone` `https://github.com/mheinsen/seec.git` `seec`


## Building SeeC

Now that we have all of SeeC's dependencies, we can build SeeC itself. SeeC uses CMake to create build files. The CMake system needs to be given the path to each of the dependencies. If no path is provided for a dependency then the build script will look in a default location (typically `/usr`).

`$` `cmake` `-DCMAKE_BUILD_TYPE=Release` `-DLLVM_INSTALL=buildpath/install/llvm` `-DWX_INSTALL=buildpath/install/wxWidgets` `-DICU_INSTALL=path/to/icu/install` `buildpath/src/seec`  
`$` `make`  
`$` `make install`

On Linux systems with Debian-style Multiarch support, there's a kludge that we have to manually specify the triple for SeeC's CMake scripts to correctly find the ICU libraries. We add the property `MULTIARCH` like so: `-DMULTIARCH=x86_64-linux-gnu`.

On Mac OS X, we must build with Clang and libc++, because of the C++11 features used by SeeC. Since XCode 4.4.1, the version of Clang distributed with XCode is capable of compiling SeeC. Make sure the "Command Line Tools" component is installed (in XCode's Preferences -> Downloads), and then setup the build like so:

`$` `cmake` `-DCMAKE_BUILD_TYPE=Release` `-DCMAKE_CXX_FLAGS="-std=c++11 -stdlib=libc++"` `-DCMAKE_EXE_LINKER_FLAGS="-stdlib=libc++"` `-DCMAKE_SHARED_LINKER_FLAGS="-stdlib=libc++"` `-DLLVM_INSTALL=buildpath/install/llvm` `-DWX_INSTALL=buildpath/install/wxWidgets` `-DICU_INSTALL=path/to/icu/install` `buildpath/src/seec`  
`$` `make`  
`$` `make install`

### Additional options.

The following preprocessor definitions affect SeeC's build.

* `SEEC_USER_ACTION_RECORDING` Enables SeeC's user action recording feature.
* `SEEC_SHOW_DEBUG` Show a debug log window in the trace viewer.
