## Info

For all of the below, tests are conducted using (as yet unpublished) test system that allows me to hit many compiler/generator configurations in one go. They will be released on their own and ported to CMake's test framework soon. My tests cover basic standard D code compilation, some mixed C/D code compilation, referring to external libraries and functionality of UseD.

Note carefully the [Potential Pitfalls](#potential-pitfalls).

## Operating systems

### Tested and working

* Linux
* Windows

### Untested, but assumed working

* OS X

## Compilers

### Tested and working

* Linux
  * dmd (>=2.053)
  * gdc (>=2.055)
  * ldc (>=2.063.2)

* Windows
  * dmd (2.065.0) (64-bit)

### Untested but assumed working

* Older versions of the above listed compilers

## Generators

### Tested and working

* Makefile generators
* Visual Studio / VisualD
* Ninja

### Not tested, assumed *not* working

* XCode generator

## Potential Pitfalls

* 32 bit DMD on Windows doesn't get along with MSVC, thanks to optlink. I have no intention of working around that at this time
* As hinted at above, I've only been testing 64-bit DMD on Windows. 32-bit ought to work, but OPTLINK problems are currently up to you
* On Windows, Makefile generators get caught in infinite loops due to a bug in the path handling in my dependency tracking code. This will be fixed soon.
* Ninja currently needs to be Ben's fork: <https://github.com/mathstuf/ninja/tree/dev/ldc-depfile-support>, since upstream Ninja has rejected his patches to support DMD-style dependency files. A fix for this is also in the works
* Related to the above, Ninja will not work with older GDCs (such as GDC-4.6 on Ubuntu Raring), as that GDC doesn't support the -fmake-deps flag that Ninja currently needs. The fix for the previous pitfall will also fix this pitfall
