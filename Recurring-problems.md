# Recurring security problems in embedded devices

## bootloader

### Console

The bootloader console is a good start of a nice hack.


## Linux

### /dev/mem

Many vendor devide (for different reasons) to not put drivers into the Linux kernel. The way they end up writing drivers is in userland. For these drivers to 
be able to access the hardware often the /dev/mem kernel interfaces is used. Opening this interface gives the root user full access to the whole device memory.

### Adress space layout randomisation is not enabled

ASLR is an important feature to prevent "old school" buffer overfow attacks. Without this option enabled a exploited buffer overflow is easy to reproduce on other devices.

###  GPL

The Linux kernel is quite a huge beast and it is quite easy to forger to properly close down interfaces. First of all you must be aware that the Linux kernel is GPL software and that you are required to publish the code and build system to your users. This normally has all kinds of implications. 

### Kernel config

There is a lot of security that can be addess by tweaking the kernel config

#### Magic sys-req

Can be used to bypass .. anything make sure is it disabled

#### debug option 

Serial output.

## Userland

### Compiler flags

Missing stack cookies, debug enabled