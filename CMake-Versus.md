This page is a work in progress.

| Item                                            | CMake  | dub  | rdmd | Makefiles | VS/VD configs | sh scripts | bat scripts | Scons  | Premake   |
|-------------------------------------------------|--------|------|------|-----------|---------------|--------------|-------------|--------|-----------|
| Cross-platform                                  | yes    | yes  | yes  | yes       | no            | somewhat   | no          | yes    | yes       |
| Supports Cross-compilation                      | yes    | no   | no   | yes       | no            | yes        | yes         | yes?   | yes       |
| Build platform installers/packages              | yes    | no   | no   | no        | no            | no         | no          | no     | no        |
| Integrated testing platform                     | yes    | no   | no   | no        | no?           | no         | no          | no     | no        |
| Compile C, C++, and D code                      | yes    | no   | no   | yes       | yes           | yes        | yes         | yes?   | yes?      |
| Finds library dependencies                      | yes    | no   | no   | no        | no            | no         | no          | no     | no        |
| Tracks dependencies for incremental compilation | yes    | yes  | yes  | yes       | yes           | no         | no          | yes?   | yes?      |
| Automatically compile in all required sources   | no     | yes  | yes  | no        | no            | no         | no          | no     | no        |
| Build independently of itself (1)               | no     | no   | no   | no        | no            | no         | no          | ?      | sometimes |
| IDE Support                                     | yes    | some | no   | yes       | little        | some       | none?       | some   | some      |
| Eclipse                                         | yes    | yes  | no   | yes       | no            | yes?       | no?         | yes?   | yes       |
| Visual Studio                                   | yes    | yes? | no   | no        | yes           | no         | no          | no     | yes?      |
| KDevelop                                        | yes    | no   | no   | yes       | no            | yes?       | no          | yes?   | yes?      |
| XCode                                           | some   | no   | no   | yes?      | no            | no?        | no          | no?    | no?       |
| CodeBlocks                                      | yes    | no   | no   | yes       | no            | yes?       | no          | yes?   | yes?      |
| MonoDevelop                                     | yes?   | yes  | no   | yes?      | yes?          | no?        | no?         | no?    | no?       |
| Supports generating code                        | yes    | no   | no   | yes       | yes           | yes        | yes         | yes    | yes?      |
| Configuration language                          | custom | json | none | custom    | xml           | shell      | basic       | python | lua       |

Cross-platform
==============

Does the tool run on at least Linux, OS X, and Windows?

Supports cross-compilation
==========================

Can the tool be used with a cross-compiler?

Build installers/packages
=========================

Can the tool be used to create things like NSIS installers, WiX installers, ZIP archives, TGZ archives, DEB packages, RPM packages, etc.?

Makefiles and similar are “no” due to the difficulty in implementing all of those.

Integrated testing platform
===========================

Does the tool offer a “make test” functionality, that runs all of your tests and logs the results?

Makefiles and similar are “no” due to the difficulty in implementing all of those.

Compile C, C++, and D code
==========================

Does the tool support compiling code in all three of those languages within one “make” or similar?

Finds library dependencies
==========================

Does the tool support finding common libraries at configure-time?

Makefiles and similar are “no” due to the difficulty in implementing all of those.

Tracks dependencies for incremental compilation
===============================================

Does the tool keep track of what source files depend on which others for doing incremental builds?

Automatically compile in all required sources
=============================================

Does the tool automatically resolve all need sources without them being explicitly spelled out?

Build independently of itself
=============================

Do the configuration files for the tool produce build files that operate separately from the tool?

Premake does, but only for simple things. More sophisticated configurations that approach the features
offered by CMake will required a Premake binary to be availabe.

IDE Support
===========

Can users of a given IDE seamlessly use the tool?

CMake itself supports XCode, but the D support does not.

Supports generating code
========================

Can the tool facilitate building (and running) a binary that produces code which is subsequently
built using the tool, without having to externally orchestrate the calls, and such that it can
still support cross-compilation?

Configuration language
======================

What language are the configuration files written in?
