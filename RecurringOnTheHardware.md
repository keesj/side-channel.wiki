Stolen from: https://conference.hitb.org/hitbsecconf2013kul/materials/D2T3%20-%20Job%20de%20Haas%20-%2020%20Ways%20Past%20Secure%20Boot.pdf

# JTAG 

JTAG access is often not disabled

# UART

For development purposed and often for in factory personalisation there is very very often a UART hidden somewhere on a test pad.

# Bootloader access

That same UART will often provide access to a bootloader that accepts Serial input (from memory write to load image or change command line or "start executing at address x)

# Overriding boot source medium

Allow the Soc to boot or load from a different medium.

# TOCTOU in verifivaction

Time between check and use can be exploited by replacing the medium (or flipping bits) between check and use.

# Timing attacks

Unsafe security practices allow function like memcmp to leak inforation about keys/passwords 

# Glitch sensitivity

yea.. allows to modify the flow or an application while HW & Code are perfectly correct.

#  Design mistakes

* Accepting empty signature as correct
* Not signing the headers
* Allowing to change the load address, size of the device
* Accepting non verifield components during loading (cmdline,device tree)

# Accesibility of the ROM / Bootloader code

# Crypto sanitization

After the boot code uses cryptographic engines they may 
become available for generic code

# Firmware Upgrade / Recovery flaws


# Relying on unverified code

# Service backdoor / password

# State errors

Where is state stored? How can a state sequence be influenced?

# Driver weaknesses

# ROM patching functionality


# Decryption ≠ Authentication

# Inappropriate signing  area

# Key management

Disclosing signing keys

# Weak signing keys/methods