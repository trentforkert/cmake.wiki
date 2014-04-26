## Operating systems

**WARNING: This information may be out-dated. I'll make this current again once things have stabilized.**

### Supported

* Linux
* Windows

### Untested

* OS X

## Compilers

### Fully supported

* dmd (git master)
* gdc (>=2.062, possibly earlier builds)

### Partially supported

These compilers will work for basic projects, but will not link all libraries correctly, as they do
not allow shared libraries to be specified on the compiler command line.

* dmd (older builds)
* ldc

## Supported Generators

* Any of the Makefile-based (or similar) generators
* Visual Studio / VisualD

## Potential Pitfalls

* Projects building with 32-bit dmd on Windows may encounter troubles mixing C and D source in the same
project, because of Optlink.
