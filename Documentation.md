## Simple command-line utility

The utility supports multiple 1-, 2- or 4-relays USB boards. The boards are identified by their "unique serial" string. 4 and 8-relays boards not tested yet.

**Usage and examples**: see the [readme file in the "commandline" project](https://github.com/pavel-a/usb-relay-hid/blob/master/commandline/README-hidusb-relay-cmd.txt).

For more robustness, the utility will read back the relay state after on/off command; the exit code is success (0) only if the read-back status is correct.

Supported platforms: Windows (all versions, 32 and 64-bit), Linux (any version on LE arch, via libusb 0.1)

## C/C++ Library

Not ready yet. The API will be based on the Windows DLL provided by the manufacturer(s).


## Dependencies and license

The only runtime dependency is libusb (currently v0.1, later maybe v. 1.x) on Linux or other platforms that have libusb.  
We do not want to use any 3rd party HID libraries because they are more complicated, not always available, and we'd rather avoid touching non-USB devices (BT, I2C or whatever).    
Tweaking of device detection (ex. udev scripts on Linux) may be needed to properly configure the devices.

On Windows: using the built-in HID support, no extra run time dependencies at all.
To build, requires Windows Driver Kit (WDK) 7.1 or newer.

The C runtime shared library (libc, Visual C++ ...) may be required, unless the software is built statically.

## Usage (hardware, electrical design)

The E-bay sellers provide the scheme and details on the electric connection.