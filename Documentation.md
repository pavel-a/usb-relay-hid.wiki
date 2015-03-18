## Command-line utility

The utility supports multiple 1-, 2- 4- or 8-relays USB boards. 

**Usage and examples**: see the [readme file in the "commandline" project](https://github.com/pavel-a/usb-relay-hid/blob/master/commandline/README-hidusb-relay-cmd.txt).

It works on Windows (any version, 32 and 64-bit), Linux (any version, via libusb 0.1), Apple OS X 10.9+.

Note: I do not have 4 and 8-relays devices, so these not tested yet.

On Windows and OS X it runs using the built-in HID support, no extra run time dependencies at all, and no admin rights needed.

On Linux, tweaking of device detection (ex. udev scripts) may be needed to allow non-root users access the devices.

On Linux or other platforms that use libusb, the libusb library must be installed (currently v0.1, later maybe v. 1.x).  
Unless the software is built statically, the C runtime libraries (libc or Visual C++ runtme) must be installed.

## C/C++ Library

The library, `usb_relay_device.dll`, is reproduction of the Windows DLL provided by resellers of the devices.  
The interface .h file is `lib/usb_relay_device.h`  

On Mac OS X the name of the library is `usb_relay_device.dylib`, on Linux - `usb_relay_device.so`.

Documentation: [doc/Readme_USB-Relay-DLL.md](https://github.com/pavel-a/usb-relay-hid/blob/master/doc/Readme_USB-Relay-DLL.md)

## Hacking

Source tree:

 * `commandline` - the command line utility 
 * `lib` - the library
 * `doc` - documentation (see also docum files in other dirs)
 * `windows-vs` - Stuff specific for building on Windows, using VS 2013 or 2008:  
   The VS solution files and VS projects specific to Windows.

## How to build

 * **Linux**: `cd commandline/makemake && make`
 * **OS X**:  `cd commandline && xcodebuild`
 * **Windows**: Run Visual Studio; open the solution in windows-vc dir. Select configuration and build.

Required to build:
 * Windows, VS 2013 Communtity edition: just this, and its matching SDK.
 * Windows, VC++ 2008, 2010: Windows Driver Kit (WDK) 7.1 or newer.
 * Windows with GCC/Mingw: not yet.
 * OS X: Xcode 6 and IOKit framework
 * Linux: libusb-devel + standard C toolkit package.

We do not want to use 3rd party Linux HID libraries instead of libusb, because they tend to be more complicated than libusb, and not always available.

## Hardware, electrical design

The E-bay merchants provide the scheme and details on the electric connection.
There are various models: for 250V AC, 12 or 5V DC, and others.

**WE DO NOT TAKE RESPONSIBILITY FOR ANY DAMAGE**. Use the software on your own risk.
