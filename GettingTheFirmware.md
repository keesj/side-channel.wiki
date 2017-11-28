There are a few "traditional" ways of getting the firmware

Reading the flash / mmc contents:
* https://www.flashrom.org/Flashrom (read SPI chips)
* JTAG/OpenOCD (pretty similar to SPI hence same hardware can often be used

Getting the firmware differently:
* Get the firmware by downloading a software update from the website

Bootloader/UART:
* Many target boards have a bootloader and quite often they even provide a prompt for the developers to interact with over a UART.

Commecrial services:

* If you do not feel like DIY you can pay a service do to so

* https://russiansemiresearch.com/en/service/
* https://www.eevblog.com/forum/microcontrollers/need-a-help-for-chip-dump/msg422555/#msg422555