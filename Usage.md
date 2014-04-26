## Getting started

1. Add a file called CMakeLists.txt to the root of your project tree, with contents like:
    
        cmake_minimum_required(VERSION 3.0)
        project(ExampleProject D)
        add_subdirectory(src)
2. Inside the src directory, add another CMakeLists.txt file, with contents like:

        add_library(example example.d)

## More advanced

**WARNING: Everything beyond this point is likely to disappear or be altered in breaking ways. I'll update this again once this is no longer a pressing concern.**

Additional functionality and helper functions are provided in the UseD module.
To use it, add a line in your CMakeLists.txt:

    include(UseD)

This will add D-specific functions:
* `add_d_target`: Infers target type (executable/library), and needed sources and libraries. It can also generate ddoc, unittests and install targets.

        add_d_target(<target>
            [EXECUTABLE | STATIC_LIBRARY | SHARED_LIBRARY]
            [SOURCES] <source1> [<source2> ...]
            [VERSION_IDENTS <ident1> [<ident2> ...]]
            [DEBUG_IDENTS <ident1> [<ident2> ...]]
            [IMPORT_DIRS <dir1> [<dir2> ...]]
            [TEXT_IMPORT_DIRS <dir1> [<dir2> ...]]
            [FLAGS <flag1> [<flag2> ...]]
            [COVERAGE <pct>]
            [DEPRECATED ALLOW | WARN | ERROR]
            [ENFORCE_PROPERTY TRUE|FALSE]
            [WARNINGS_ARE_ERRORS TRUE|FALSE]
            [STRICT]
            [GENERATE_UNITTESTS]
            [GENERATE_DDOC]
            [GENERATE_INSTALL]
            [EXCLUDE_FROM_ALL]
        )
    This should be mostly self-explanatory to D developers. `EXCLUDE_FROM_ALL` prevents the target
    from being added to the default build. `STRICT` is the same as `DEPRECATED ERROR ENFORCE_PROPERTY true
    WARNINGS_ARE_ERRORS true`.

    One hat trick this does is library detection. It piggybacks off of `pragma(lib)`, such that if a D
    module has:

        pragma(lib, "png");

    You can put the following in your CMakeLists.txt:

        find_package(PNG REQUIRED);
        set(_d_link_target_png ${PNG_LIBRARIES})

    And any D code compiled via `add_d_target` will automatically link to libpng (and libz).
* `add_d_conditions`: Sets conditional compilation flags.

        add_d_conditions(
            [TARGET <target>]
            [VERSION <ident1> [<ident2> ...]]
            [DEBUG <ident1> [<ident2> ...]]
        )

    This will add the specified identifiers to the compilation flags of the specified target,
    or, if no target is specified, the current scope.
* `add_d_unittests`: 

        add_d_unittests(<target>
            BASED_ON <base_target>
            [COVERAGE <pct>]
        )

    Adds unittest target with compilation flags and sources from `<base_target>`. Will only
    do anything if `enable_testing()` has been called.
* `create_ddoc`: Creates DDoc for modules in the specified `<base_target>`.

        create_ddoc(<target>
            BASED_ON <base_target>
            [OUTPUT_DIRECTORY <dir>]
            [MACRO_FILES <macro_file1> [<macro_file2> ...]]
        )
* `include_text_directories`: Analogue to `include_directories` for D's `import()`.

        include_text_directories(
            [TARGET <target>]
            <dir1> [<dir2> ...]
        )