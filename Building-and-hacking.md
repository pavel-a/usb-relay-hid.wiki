## Source

The source tree:

 * `commandline` - the command line utility and low-level USB HID layer
 * `lib` - the dynamic library
 * `doc` - documentation (see also docum files in other dirs)
 * `windows-vs` - Stuff specific for Windows:  
   - Visual Studio solution files, projects specific to Windows.
   - Windows GUI demo program
 * test - test scripts for the library and examples

## How to build

 * **Linux**: `cd commandline/makemake && make`
 * **OS X**:  `cd commandline && xcodebuild`
 * **Windows**: Run Visual Studio; open the solution in `windows-vs` dir. Solution and project files are specific for each supported VS version. Select desired configuration(s) and hit the Build button. 
 * Windows with GCC/Mingw: not done.

Required to build:
 * Windows: VS 2015 Community edition, and its matching SDK.
 * Windows: VS 2013 Community edition, and its matching SDK.
 * Windows: VS 2008, 2010 (or VC++ Express): needs also Windows Driver Kit (WDK) 7.1 or newer for Win7 (not Win8 or Win10!).
 * OS X: Xcode 6.1 and IOKit framework
 * Linux: libusb-devel + standard C & make toolkit package.

We do not want to use 3rd party Linux HID libraries instead of libusb, because they tend to be more complicated than libusb, and not always available.

### Producing a release

The make-release-xxxx scripts copy build products to a common "release" directory. Each make-release script is for one platform. Files built on all platforms can then be combined in a single archive. Copying common files (docs, .h files, tests) duplicates in each script (yep, that's bad).

## TO-DOs

* Update to libusb 1.x ?
* Use cmake to produce makefiles and VC++ projects

