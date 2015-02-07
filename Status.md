## Info

For all of the below, tests are conducted using my (as yet unpublished) test system that allows me to hit many compiler/generator configurations in one go.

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

* ~~32 bit DMD on Windows doesn't get along with MSVC, thanks to optlink. I have no intention of working around that at this time~~
* ~~As hinted at above, I've only been testing 64-bit DMD on Windows. 32-bit ought to work, but OPTLINK problems are currently up to you~~
* There is now a `-m32coff` flag that you can specify for DMD: `cmake -DCMAKE_D_COMPILER="C:\path\to\dmd -m32coff"` should work. I have yet to test this functionality.

