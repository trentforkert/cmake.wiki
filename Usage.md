## Getting started

1. Add a file called CMakeLists.txt to the root of your project tree, with contents like:
    
        cmake_minimum_required(VERSION 3.0)
        project(ExampleProject D)
        add_subdirectory(src)
2. Inside the src directory, add another CMakeLists.txt file, with contents like:

        add_library(example example.d)

## More advanced

Additional functionality and helper functions are provided in the UseD module.
To use it, add a line in your CMakeLists.txt:

    include(UseD)

This will add D-specific functions which offer additional functionality on top of what CMake itself provides. Documentation for each of these is kept at the top of [the module itself](https://github.com/trentforkert/cmake/blob/d_support2/Modules/UseD.cmake) or you can view [the generated HTML](http://trentforkert.github.io/cmake/module/UseD.html)
* `add_d_unittests`
* `add_d_conditions`
* `add_ddoc`
* `add_d_headers`
* `d_enforce_properties`

## Text Imports

If you need text imports (dmd's -J switch), you'll want to call `include_directories` with the text parameter. [See the online docs here](http://trentforkert.github.io/cmake/command/include_directories.html).

