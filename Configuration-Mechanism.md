While an advanced user should be able to clone and modify the firmware repository, the real goal is for something which a less experienced user can customize merely by making some configuration choices in a GUI.

## How Configuration Gets Loaded into a Node

* Ideal - Over the Air (OTA)

A user would enter the node's unique ID number (or scan a barcode?) into a GUI/Webapp/mobile app, select their settings and hit "send".  They would then connect the node's power/batteries while holding down a configuration button.  The node then asks the network for a block of configuration data, which it remembers (stores in MCU flash).

* Tolerable - Local USB

One end of the node's circuit board has USB contact fingers, which when thickened by a plastic doubler on the back allow it to be temporarily plugged into a computer's USB port.  It then shows up as either a USB mass storage device ("USB memory stick") to which a small configuration file is written, or a USB HID device to which configuration data is sent (zero software installation, vs minimal software installation).

This does have the distinct advantage of working even when there is no TTN gateway coverage locally.  In fact, if using the HID mode we should probably have a way to simulate the network by talking to the node over USB rather than the radio, either just for debug interaction or potentially uplinking the packets to TTN infrastructure by way of the user's PC and its network.

* BAD - USB Serial or other custom driver scheme

This is particularly a problem for users of Windows systems, though Arduino does survive it (though doubtless with some turned-away users in the process).  For a power user however, having debug output available in a USB-serial mode, and bootloader for reflashing the actual firmware are definite advantages, so it is something we want to support as a secondary/optional mode.

* Option: BTLE from phone app

Having a node that also has a BTLE radio is an interesting variation, possible based on an NRF51822 module instead of a plain MCU.  But it adds about $4 in cost, and a phone may not be the right tool for configuration.  These would however be handy alternative forms to build - can use them with a phone for networking coverage mapping, too.  Hopefully if the basic node is based on a Cortex-M, porting the firmware to a BTLE-enabled Cortex-M won't be too hard.

* Option: micro SD card

There are some potential use cases where storing more data locally than can be transmitted is useful, or where preloaded data needs to be used locally (audio output, complex LED patterns, etc).  If an SD card were connected to the node via SPI for that, the node could also read a configuration block from it.