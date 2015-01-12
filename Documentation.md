## Simple command-line utility

The utility supports multiple 1-, 2- 4- or 8-relays USB boards. The boards are identified by their "unique serial" string. 

Note: I do not have 4 and 8-relays devices, so these not tested yet.

**Usage and examples**: see the [readme file in the "commandline" project](https://github.com/pavel-a/usb-relay-hid/blob/master/commandline/README-hidusb-relay-cmd.txt).

For more robustness, the utility will read back the relay state after on/off command; the exit code is success (0) only if the read-back status is correct.

Supported platforms: Windows (any version, 32 and 64-bit), Linux (any version on LE arch, via libusb 0.1), Apple OS X 10.9+.

## C/C++ Library

Not ready yet. The API will be based on the Windows DLL provided by the manufacturer(s).


## Dependencies and license

The only runtime dependency is libusb (currently v0.1, later maybe v. 1.x) on Linux or other platforms that have libusb.  

Tweaking of device detection (ex. udev scripts on Linux) may be needed to properly configure the devices.

On Windows and OS X: using the built-in HID support, no extra run time dependencies at all, and no admin rights.

The C runtime shared library (libc, Visual C++ ...) may be required, unless the software is built statically.

Required to build:
 * Windows: Windows Driver Kit (WDK) 7.1 or newer.
 * OS X requires Xcode 6 and IOKit
 * Linux: libusb-devel

We do not want to use 3rd party HID libraries because they tend to be more more complicated than libusb, and not always available.

## Hardware, electrical design

The E-bay sellers provide the scheme and details on the electric connection.
There are various models: for 250V AC, 12 or 5V DC, and others.

**WE DO NOT TAKE RESPONSIBILITY FOR ANY DAMAGE**. Use the software on your own risk.
