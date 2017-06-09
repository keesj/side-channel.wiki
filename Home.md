# Information and resource about hardware security



# Architecture

The what and why of performing side channel attacks

## Goals of side channel attacks

--Get keys
--Exploit ohter systems/the network
--Monitor activity
--Enhance/bypass limitations(e.g. exit the walled garden)
--Fun/be the first
--For the web the target is often to steal credentials

## Learning about security problems in embedded devices

--Recurring problems
--Inherent problems
---updates
--Crypto

## Techniques besides side channel

Techniques
-Overflow/dos
--Classical
--ret2libc
-Impersonation
-reverse engineering
-Fuzzing
-Design problems (algorithm usage/RNG/entropy/trust)


-DPA/SPA
-Fault injection
-Rowhammer
-JTAG
-Timing attack
-Documenting/annotating code
-Attacking embedded software/firmware
-Getting the firmware
-Attacking embedded hardware(serial/jtag/mmc/usb/net)


## Hardware 
-DPA/SPA
-Oscilloscopes
-Logic analyzer
-FPGA
-FPGA +ADC/DAC
-RF/SDR

## Tools

-Compiler
-Linker
-Debugger(s)
-Radar2 hex edit
-Serial/tty/ts
-Python
--struct/exect/ctype
--libulator
-ld_preload
-gdb hooks
-as root/the linux system
--ssh,netcat,vim,sed,awk,grep,strings,gdb,readelf,hexdump,file

## Hardware tools

- [[Chipwhisperer]]
-Bus pirate
-FDTI and clones
-FPGA (Implementing a protocol)
-Wireless (RF)

## Interface bypass

-In binaries
-Kernel interface
-Pop a shell

## Android

--adbd and gdb support

## The network
--DNS/ARP

## Learning material
-Assembly basics
-Creating a payload
-Information about processes


About this wiki. This wiki was created by keesj and his hosted on http://mm.mmapps.net using jingo and back-up ed on [github](https://github.com/keesj/side-channel/wiki)