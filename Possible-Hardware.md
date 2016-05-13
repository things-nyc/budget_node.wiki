# Radios

* RFM95 - This is an SPI peripheral that does the raw radio-modem functionality.   An MCU must implement the networking code.  It is based on an SX1276 chip and available in a 915 MHz version for the US market.  Costs $10-13 in single quantity depending on source.

* RN2903 - This has the same SX1276 chip packaged with a PIC microcontroller that implements the network protocol.  Interface to the target MCU is via a serial UART? Apparently later this year it will be possible to run custom code on that MCU inside the module.  The RN2903 is the US 915 MHz version (RN2483 is a similar module for Europe).   Cost ~$15/ea from digikey.

* SX1276 on a custom circuit - this could be an interesting direction for long-range experiments.  Harder to get right, and likely certification costs.

* STM32 + LoRa chip - Announced, not yet available, will be worth keeping an eye on.

# Microcontrollers

An MCU is needed to both run the networking coded (LMiC or other) and to take measurements and decide which ones are worth reporting.

* ATmega-based Arduino

This does not look too favorable, as the ATmega328p apparently lacks the memory to run full LMiC.  There is apparently a smaller version out there, or it could be used with something like an RN2903 that implements LMiC in an MCU included in the module.  A larger ATmega is also possible, but likely looses most advantages.  Since the goal is *not* to require programming, compatibility with the Arduino IDE isn't necessarily that important.

* LPC/Freescale Kinetis KL25Z/KL26Z

This is a small, inexpensive ARM Cortex M0 Microcontroller with 64K, 128K or more of program flash.  It has a USB peripheral which can be either a device (to plug into a computer) or a host (to talk to USB peripherals, with some software challenge).  The KL25Z is supported in the mbed online environment, while the KL26Z is used on the Teensy-LC (albeit with an expensive accessory programmer).  Bare chip is in the $4 range, Kinetis Freedom board is $15.   Need another one or a freedom board, teensy, etc to function as an SWD programmer with OpenOCD.

* ST-Micro STM32 series

These are Cortex M0, M3, M4 etc parts with various flash sizes and peripherals.  They're a familiar option, but there isn't currently a compelling argument.  GCC and some mbed support.

* NRF51822 / 52832 

These are ARM Cortex M0 and M4 chips with a built in 2.4 GHz Bluetooth Low Energy radio, which could be interesting for bridging, configuration, etc.  The NRF51822 is available from China in a $8 pre-certified module, but has somewhat limited I/O peripherals.  Some support in mbed and generic GCC.  Requires an openocd interface, custom programmer, or jlink.

* TI MSP430

These allegedly have very low power consumption.  Not sure of flash sizes.  Not familiar with dev tools.

* Microchip PIC

Really a range of offerings.  Not that familiar with capabilities or dev tools.  Trying to fully reprogram the PIC inside the RN2903 could be an interesting hack, to get all-in-one capability ourselves before the eventual release of an SDK to run custom code in it.