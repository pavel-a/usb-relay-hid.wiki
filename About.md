# About

![](http://vusb.wdfiles.com/local--files/project:driver-less-usb-relays-hid-interface/relay1.jpg)
![](http://vusb.wdfiles.com/local--files/project:driver-less-usb-relays-hid-interface/relay2.jpg)
![](http://vusb.wdfiles.com/local--files/project:driver-less-usb-relays-hid-interface/relay8.jpg)

The goal of this little project is to provide open source API for low-cost USB HID relays 
(search on eBay for "5V USB Relay Programmable Computer Control For Smart Home").

The big advantage of HID-based interface is that no kernel drivers and no simulated COM-ports are needed. It is easy to detect and address the connected devices.

The vendors currently offer only API library for Windows, and only in binary form.
We are not associated with the manufacturer(s) of these devices or author(s) of the original software offered by eBay sellers.

The main project web page is on the [V-USB wiki](http://vusb.wikidot.com/project:driver-less-usb-relays-hid-interface "driver-less-usb-relays-hid-interface"). This is because the firmware of the device is based on [V-USB](http://www.obdev.at/products/vusb/index.html). V-USB enables amazingly simple and low-cost USB hardware solutions. This repository, however,  contains only the host side software.


## Binary downloads

The downloads currently are on the V-USB wiki page, [here](http://vusb.wikidot.com/project:driver-less-usb-relays-hid-interface).

## Various Notes

These projects includes firmware design for these relay boards:  
[github.com/artekw/usbRelay](https://github.com/artekw/usbRelay)  
[github.com/johannesk/usb-relay](https://github.com/johannesk/usb-relay)  by Johannes Krude

## Similar projects:

"Control usb relay - based on hidapi" [github.com/darrylb123/usbrelay](https://github.com/darrylb123/usbrelay)

"Simple Python Module for controlling usb relays", python-simple-usbarray [github.com/patrickjahns/simpleusbrelay](https://github.com/patrickjahns/simpleusbrelay)

"A tool to control a USBRelay2 board" [github.com/davidbuechi/UsbRelay](https://github.com/davidbuechi/UsbRelay)


USB Relay [github.com/johannesk/usb-relay](https://github.com/johannesk/usb-relay)  by Johannes Krude - complete with hardware and firmware, based on V-USB, but not HID - so requires a driver.