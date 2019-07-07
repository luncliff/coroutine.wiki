
# How To Import: CMake Project

## Does this library support any package manager?

Actually, you don't have to use package manager for this libary.  
`git submodule` + `add_subdirectory` will be work well!

### Try with the Vcpkg

This repository is registered as [package `coroutine`](https://github.com/microsoft/vcpkg/tree/master/ports/coroutine) in [microsoft/vcpkg](https://github.com/microsoft/vcpkg). Try the awesome tool!

```console
$ vcpkg install coroutine
The following packages will be built and installed:
    coroutine[core]:x64-osx
Starting package 1/1: coroutine:x64-osx
Building package coroutine[core]:x64-osx...
-- ...
The package coroutine:x64-osx provides CMake targets:

    find_package(coroutine CONFIG REQUIRED)
    target_link_libraries(main PRIVATE coroutine)

```

## Follow the steps!

###  Check your environment

If you didn't checked your project's configuration, [please do review this document first](./build-using-cmake.md).

### If possible, use the latest CMake

> * Any reason for this?
> * Any guide for the installation?

Currently the library expects CMake 3.8 or later, which supports C++ 17 for `CXX_STANDARD`

```cmake
cmake_minimum_required(VERSION 3.8)
```


### Installing [GSL(Guideline Support Library)](https://github.com/microsoft/gsl)

The GSL is a header-only and light-weighted library.
You can just use `git clone` it and import easily.

```sh
cmake /path/to/project -DGSL_INCLUDE_DIR=/path/to/gsl/include
```

### Call `add_subdirectory`

Suppose your project's file tree is like the following.
Notice that [the project submodules GSL already](https://github.com/luncliff/coroutine/tree/master/external). So mostly you don't have to manage `GSL_INCLUDE_DIR` manually. 
Let the command `git submodule` will do the work for you.

```console
$ git submodule update --init --recursive
...
```

However this document will assume you wanted to use custom path.

```console
$ tree -L 2 /path/to/project
/path/to/project
├── CMakeLists.txt
├...
├── gsl         # <-- already placed GSL at your path
│   ├...
│   └...
├── coroutine   # <-- you submoduled this library
│   ├...
│   └...
├...
└...
```

In your CMakeLists.txt, call `add_subdirectory`.

```cmake
# if you submoduled the coroutine's master branch, 
# you don't have to set this cmake variable.
set(GSL_INCLUDE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/gsl/include)
add_subdirectory(coroutine)
```

#### Test will be skipped automatically

The library won't build test codes [unless it is not a root project](https://github.com/luncliff/coroutine/blob/master/CMakeLists.txt#L56).
Since you're using `add_subdirectory`, they will be skipped for your build time!

```cmake
# See the `coroutine/CMakeLists.txt`
if(TEST_DISABLED)
    message(STATUS "Test is disabled.")
    return()
elseif(IOS OR ANDROID)
    message(STATUS "Mobile cross build doesn't support tests")
    return()
elseif(NOT ${CMAKE_SOURCE_DIR} STREQUAL ${CMAKE_CURRENT_SOURCE_DIR})
    message(STATUS "This is not a root project. Skip tests")
    return()
endif()
```

### Call `target_link_libraries`

The library's CMake configures some `PUBLIC` settings. 
So just using `target_link_libraries` for it will do all the necessary work for you. 
Such as compiler option, dependent system libraries, etc.

```cmake
target_link_libraries(your_project_name
PUBLIC
    coroutine
)
```

## Questions & Trouble Shooting

### (Report your trouble)!

> ...
