EM fault injection:

https://www.usenix.org/system/files/conference/woot17/woot17-paper-cui.pdf
https://recon.cx/2017/montreal/resources/slides/RECON-MTL-2017-BADFET.pdf

VCC glitching:
ICE40 based
https://threadreaderapp.com/thread/1003312545862684673.html

https://www.youtube.com/watch?v=6Pf3pY3GxBM (liveoverflow fpga based)

Chipwhisperer over course :p


## UART Attacks

* Glitching the size of a buffer being sent to the UART (typical will result in dumping of the rom/code to the UART)
* Sending a break signal may unlock features (https://docs.kernel.org/admin-guide/sysrq.html ) this can be sent over UART or even USB HID sometimes
* On some phones (QCOM) for example the USB port doubles as a UART depending on the resitance of the OTG port
* Often a bootloader will allow to interrupt the boot process and therefore bypass any chain of trust. It is not because the bootloader does not output anything that is it not listening to messages over serial (e.g. sending newlines while booting might drop you a bootloader prompt)