## Dependencies

SeeC has a number of external dependencies, namely:
* [LLVM](http://www.llvm.org/)
* [seec-clang](https://github.com/mheinsen/seec-clang) (a slightly modified version of [Clang](http://clang.llvm.org/))
* [ICU](http://site.icu-project.org/)
* [wxWidgets](http://www.wxwidgets.org/)

## CMake

SeeC uses CMake to create build files. The CMake system needs to be given the location of SeeC's required libraries, currently this is done by providing paths to the install locations of the libraries:
`cmake -DLLVM_INSTALL=/path/to/llvm/with/seec-clang -DICU_INSTALL=/path/to/icu /path/to/seec`

If CMake can't find wxWidgets, you can specify the location of the wx-config executable using `-DwxWidgets_CONFIG_EXECUTABLE=/path/to/wx-config`.