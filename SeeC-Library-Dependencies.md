This page documents the link-time dependencies of the SeeC libraries.

## SeeCClang

### Internal:
* SeeCUtil
* SeeCTrace

### External:
* TODO


## SeeCDSA
None.


## SeeCICU

### Internal:
* SeeCUtil  

### External:
* LLVMSupport
* ICU


## SeeCPreprocessor
None (header-only library).


## SeeCRuntimeErrors

### Internal:
* SeeCICU
* SeeCUtil

### External:
* LLVMSupport
* ICU


## SeeCRuntimeTracer

### Internal:
* SeeCExecutionTracer
* SeeCTrace
* SeeCUtil
* SeeCRuntimeErrors

### External:
* LLVM component: bitreader
* LLVM component: asmparser
* LLVM component: target
* LLVM component: jit
* LLVM component: support
* LLVM component: core


## SeeCTrace

### Internal:
* SeeCDSA
* SeeCUtil
* SeeCRuntimeErrors

### External:
* LLVMSupport
* TODO


## SeeCExecutionTracer


## SeeCRecordExternal


## SeeCReplaceCStdLibIntrinsics


## SeeCUtil


## SeeCwxWidgets

