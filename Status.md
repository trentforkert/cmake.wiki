## Info

For all of the below, tests are conducted using (as yet unpublished) test system that allows me to hit many compiler/generator configurations in one go. They will be released on their own and ported to CMake's test framework soon. My tests cover basic standard D code compilation, some mixed C/D code compilation, referring to external libraries and functionality of UseD.

Note carefully the [Potential Pitfalls](#potential-pitfalls).

## Operating systems

### Tested and working

* Linux
* Windows
* OS X

## Compilers

### Tested and working

* Linux
  * dmd (>=2.053)
  * gdc (>=2.055)
  * ldc (>=2.063.2)

* Windows (8)
  * dmd (2.065.0) (64-bit)

* OS X (10.9.4)
 * dmd (2.065.0) (64-bit)

### Untested but assumed working

* Older versions of the above listed compilers

## Generators

### Tested and working

* Makefile generators
* Visual Studio / VisualD
* Ninja

### Confirmed *not* working

* XCode generator - will need someone to get Xcode to support D before I can start.
  Michel Fortin's "D for Xcode" seems promising, but dead since 2011. OS X builds will have
  to rely on Make/Ninja.

## Potential Pitfalls

* 32 bit DMD on Windows doesn't get along with MSVC, thanks to optlink. I have no intention of working around that at this time
* As hinted at above, I've only been testing 64-bit DMD on Windows. 32-bit ought to work, but OPTLINK problems are currently up to you

