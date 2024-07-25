# Information and resources about hardware security

This is a wiki!

# Architecture

The what and why of hardware security

## Goals of attacks

* Get keys
* Exploit ohter systems/the network
* Monitor activity
* Enhance/bypass limitations(e.g. exit the walled garden)
* Fun/be the first
* For the web the target is often to steal credentials

## Security problems in embedded devices

* [[Recurring problems]]
* [[Inherent Security Problems]]
* updates
* [[Crypto]]
* [[RecurringOnTheHardware]]

## Software techniques

* [[Classical overflow attacks]]
* [[ReturnOrientedProgramming]]
* [[HeapAttacks]]
* Impersonation
* [[Reverse Engineering]]
* [[Fuzzing]]
* [[PrivilegeEscalation]]
* Design problems (algorithm usage/RNG/entropy/trust)
* [[Exploitation]]

## Hardware techniques 

* [[DPA and SPA]]
* [[Fault injection]]
* Memory corruption/Rowhammer
* JTAG
* Timing attack
* Attacking embedded software/firmware
* [[GettingTheFirmware]]
* Attacking embedded hardware(serial/jtag/mmc/usb/net)
* [Flush reload](Flush-reload-side-channel)
* [[HardwareBugs]]


## Hardware tools

* [[Oscilloscopes]]
* [[LogicAnalyzers]]
* [[FPGA]]
* FPGA +ADC/DAC
* [[Software Defined Radio]] SDR/RF
* [[Chipwhisperer]]
* https://hydrabus.com/
* Bus pirate
* FTDI and clones
* FPGA (Implementing a protocol)
* Wireless [[RF]]
* [[CanBus]]
* [[EE]]
* [[Microscope]]

## Tools and tricks

* Compiler
* Linker
* [[Debuggers]]
* [[Radare2]]
* [[Serial]]/tty/ts
* Python
 * struct/exect/ctype/pwntools
* [Static code analysis](StatiCodeAnalisys)
* libulator
* ld_preload
* gdb hooks
* as root/the linux system
* ssh,netcat,vim,sed,awk,grep,strings,gdb,readelf,hexdump,file
* [[Valgrind]] dynamic analysis tools 
* [[Annotating code]]
* [Writing documentation](Writing documentation / Collaborative editing)
* [[LXC containers]]
* [[SysAdmin]]
* [[SysAdminMysql]]
* [[SideChannelSoftware]] Side channel software
* Witchcraft Compiler Collection https://github.com/endrazine/wcc
* [[SymbolicExecution]] 
* [[DeepLearning]]
* [[OpenCL]]
* [[SoftwareScanning]]
* [[UML-Visualisation]]
* [[Reporting]]
* [[Rust]]
* [[Packaging]]
* https://book.hacktricks.xyz/ 


## Interface bypass

* In binaries
* Kernel interface
* Pop a shell

## Android

* adbd and gdb support
* [[AndroidSecurity]]

## The network

* DNS/ARP

## Learning material

* [[Assembly basics]]
* Calling conventions
* [[Creating a payload]]
* Information about processes
* [[Hardware challenges]]
* Kernel related problems (and mitigations) https://github.com/hardenedlinux/grsecurity-101-tutorials/blob/master/kernel_mitigation.md
* Usb in a nutshell http://www.beyondlogic.org/usbnutshell/usb1.shtml
## Crypto

* [[Whitebox]] (at attacks)

## Resources

[[External links]] and what does not fit here