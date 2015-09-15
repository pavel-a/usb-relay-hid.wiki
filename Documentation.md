## Command-line utility

The utility supports multiple 1-, 2- 4- or 8-relays USB boards. 

**Usage and examples**: see the [readme file in the "commandline" project](https://github.com/pavel-a/usb-relay-hid/blob/master/commandline/README-hidusb-relay-cmd.txt).

It works on Windows (XP and up, 32 and 64-bit), Linux (via libusb 0.1), Apple OS X 10.9+.

Note: I do not have 4 and 8-relays devices, so these not tested yet.

On Windows and OS X it uses the built-in HID support, there are no other run time dependencies at all, and no admin rights needed.

On Linux: to allow non-root users access to the devices, tweaking of udev scripts may be needed.

On Linux or other platforms that use libusb, the libusb dynamic library must be installed (currently v.0.1; the newer 1.x packages usually install the 0.1 lib as well).
  
Unless the software is built statically, the C runtime libraries (libc or Visual C++ runtime) must be installed.

## Dynamic Library for C/C++

The library, `usb_relay_device.dll`, is a reproduction of the Windows DLL provided by E-Bay merchants.  
The interface .h file is `lib/usb_relay_device.h`  

On Mac OS X the name of the library is `usb_relay_device.dylib`, on Linux - `usb_relay_device.so`.

Library reference: see [doc/Readme_USB-Relay-DLL.md](https://github.com/pavel-a/usb-relay-hid/blob/master/doc/Readme_USB-Relay-DLL.md)

## Hacking

The source tree:

 * `commandline` - the command line utility and low-level USB HID layer
 * `lib` - the dynamic library
 * `doc` - documentation (see also docum files in other dirs)
 * `windows-vs` - Stuff specific for Windows:  
   - Visual Studio solution files, projects specific to Windows.
   - Windows GUI demo program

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

## Hardware, electrical design

There are various relay models: for 250V AC, 12 or 5V DC, with full-size or mini USB connectors.
The E-Bay merchants provide the scheme and details on the electric connection.

**WE DO NOT TAKE RESPONSIBILITY FOR ANY DAMAGE**. Use the software on your own risk.
