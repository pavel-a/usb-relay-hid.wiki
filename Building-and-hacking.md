## Source

The source tree:

 * `commandline` - the command line utility and low-level USB HID layer
 * `lib` - the dynamic library
 * `doc` - documentation (see also docum files in other dirs)
 * `windows-vs` - Stuff specific for Windows:  
   - Visual Studio solution files, projects specific to Windows.
   - Windows GUI demo program
 * `test` - test scripts for the library and examples

## How to build

### Linux

* Build command: `cd commandline/makemake && make`

* Requirements:
  * libusb-devel 0.x
  * Standard GCC & make tools package

We do not want to use 3rd party Linux HID libraries instead of libusb, because they are more complicated, and not always available.


### OS X

* Build command:  `cd commandline && xcodebuild`

* Requirements: Xcode 6.1+ and IOKit framework



### Windows

Run Visual Studio; open the solution in `windows-vs` dir. Solution and project files are specific for each supported VS version. Select desired configuration(s) and hit the Build button. 

* Supported VS versions:
 * VS 2015 Community edition, and its matching SDK.
 * VS 2013 Community edition, and its matching SDK.
 * VS 2008, 2010 (or VC++ Express): needs also Windows Driver Kit (WDK) 7.1 or newer for Win7 (not Win8 or Win10!)
 * Python add-on (PTVS) - for working on Python tests 


* Windows with GCC/Mingw: not done.

### Producing a release

The make-release-xxxx scripts copy build products to a common "release" directory. Each make-release script is for one platform. 

Files built on all platforms can then be combined in a single archive. Copying common files (docs, .h files, tests) duplicates in each script (yep, that's bad).

? Make separate downloads for each platform?

## TO-DOs

* Update to libusb 1.x ?
* Windows: make native .NET library (for VB, Powershell... instead of pinvokes). (Consider this also on Linux with Xamarin?) HELP WANTED.
* Use cmake to produce makefiles and VC++ projects

