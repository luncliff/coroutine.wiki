
# How To Start: CMake

Welcome! 
Well, this part is not about CMake's usage, nor setup of the CMake for your environment.
I'd like to give the minimum CMake example for your project here.

### CMake's Version ?

At this moment(2019), I recommend you to use at least CMake 3.8 or later.
The version is allows you to specify `17` for the `CXX_STANDARD` property(It will be commented).
**But that's not the necessary step**. 
Indeed the key part not the cmake but the compiler itself!
If you already aware of your developer environment, forget about that recommendation!

For the examples below, I will keep specifing flags related to C++ standard.
Unless you are in some complicated situation, just 3.x will be fine.

## Library: Header-Only

[`coroutine_portable`](https://github.com/luncliff/coroutine/blob/master/modules/portable/CMakeLists.txt) is the only interface target in this example project.
If you prefer to write header-only style codes, simply designating the path and flags will be enough.

```cmake
cmake_minimum_requried(VERSION 3.6)
# start a project. 
# defines cmake variables like PROJECT_NAME and PROJECT_SOURCE_DIR
project(my_coroutine_example
        LANGUAGES CXX)

add_library(my_coroutine_headers INTERFACE)

set_target_properties(my_coroutine_headers
PROPERTIES
    # macro defintions
    INTERFACE_COMPILE_DEFINITIONS "${CMAKE_SYSTEM_NAME}"
)
message(STATUS "macro defined: ${CMAKE_SYSTEM_NAME}")

# header include path
target_include_directories(my_coroutine_headers
INTERFACE
    # path for `add_subdirectoy`
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
    # path after installation ( cmake --build . --target install )
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_PREFIX}/include>
)
```

### Dealing with the compilers and their flags

I strongly recommend to define compile options together so CMake can propagate them and reduce redundant compile option definitons in 'CMakeLists.txt' or '*.cmake' files.
To do that, you have to check compiler.

```cmake
if(${CMAKE_CXX_COMPILER_ID} MATCHES Clang)
    if(WIN32) # clang-cl for windows
        target_compile_options(my_coroutine_headers
        INTERFACE
            /std:c++latest
            -fms-compatibility
            -Xclang -fcoroutines-ts
        )

        # for multiple definitions, you can do like this
        set_target_properties(my_coroutine_headers
        PROPERTIES
            INTERFACE_COMPILE_DEFINITIONS "CLANG_CL;_RESUMABLE_FUNCTIONS_SUPPORTED"
        )

    elseif(UNIX OR APPLE) # Clang or AppleClang
        target_compile_options(my_coroutine_headers
        INTERFACE
            -std=c++2a -stdlib=libc++
            -fcoroutines-ts
        )
    endif()

elseif(MSVC)
    target_compile_options(my_coroutine_headers
    INTERFACE
        /std:c++latest
        /await
    )

elseif(${CMAKE_CXX_COMPILER_ID} MATCHES GNU)
    target_compile_options(my_coroutine_headers
    INTERFACE
        -std=gnu++2a
        -fcoroutines -fno-exceptions
    )

endif()
```

Notice that I placed Clang ahead of MSVC.  
Even though clang-cl is specified with `CMAKE_CXX_COMPILER`, the CMake branch into the `MSVC` scope.
In ohter words, it behaves like it's reusing `WIN32` for the variable.
So to be precise you always have to check the compiler familiy is clang.

## Library

The only difference is that you have to list your source/header files in `add_libary`.


```cmake
cmake_minimum_requried(VERSION 3.6)
project(my_coroutine_example
        LANGUAGES CXX)

add_library(my_coroutine_lib
    # ... list of source files in relative path ...
    # ...
    libmain.cpp 
)

set_target_properties(my_coroutine_lib
PROPERTIES
    CXX_STANDARD 14 # for CMake 3.8, you can use '17' here
                    # for CMake 3.14, it can be '20'                    
)
```

If some source files are platform dependent or requires some condition, use `target_source` function.

```cmake
if(WIN32)
    target_source(my_coroutine_lib
    PRIVATE
        impl_windows.cpp
    )
elseif(APPLE)
    target_source(my_coroutine_lib
    PRIVATE
        impl_darwin.cpp
    )
elseif(UNIX)
    target_source(my_coroutine_lib
    PRIVATE
        impl_unix.cpp
    )
endif()
```

Since I already showed how to use compiler flags for C++ Coroutines, you can just copy & paste the part.
The other way is to use `target_link_libraries` function, and **inherit** those 'interface' or 'public' compiler options.

```cmake
# PUBLIC: propagate these library dependencies
# PRIVATE: consume and hide those dependencies
target_link_libraries(my_coroutine_lib
PUBLIC
    my_coroutine_headers
)
```

Isn't it simple?
In this project, [`coroutine_event`](https://github.com/luncliff/coroutine/blob/master/modules/event/CMakeLists.txt) is defined like this.


## Executable

If you already created some targets with `add_library`, the only thing you have to do is define an executable and to link it with the library.

```cmake
cmake_minimum_requried(VERSION 3.6)
project(my_coroutine_example
        LANGUAGES CXX)

add_executable(my_coroutine_exe
    # ... list of source files in relative path ...
    # ...
    main.cpp
)

target_link_libraries(my_coroutine_exe
PRIVATE
    my_coroutine_headers
    my_coroutine_lib
)
```

## That's all !

If you want to know more about the CMake and its usage, I recommend these materials.

* https://github.com/ruslo/CGold
* https://cliutils.gitlab.io/modern-cmake/
