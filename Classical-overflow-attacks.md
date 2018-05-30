# Resources

* [Basic info on overflows and how they work](http://homes.soic.indiana.edu/yh33/Teaching/I433-2016/lec13-HeapAttacks.pdf)

# How to disable ASLR 

One counter measures against classical overflow attacks is address space layout randominsation. This recudes the chances of an attack and seriously reduces the chances of a repeated attack. If you are training you are better disabling this (linux kernel?) feature. 


```bash
setarch `uname -m` -R ./mycode
```

The second way is to echo 0 to /proc/sys/kernel/randomize_va_space [link](https://askubuntu.com/questions/318315/how-can-i-temporarily-disable-aslr-address-space-layout-randomization)

# How to enable execute on stack

An other feature often found on systems to prevent explotation of overflows is to sperate memory into executable memory and writable memory. This means the stack and often heap will not be marked executable (NX bit and similar). The default behaviour depends per system but there is a way to intrument the loadable file(ELF) to explicitely request and executable stack. 

The [execstack](http://www.tutorialspoint.com/unix_commands/execstack.htm) tool can be used for this

```bash
/usr/sbin/execstack ss ./mycode
```

# Training

* [IOarm wargame](http://ioarm.netgarage.org/) Upload your ARM exploints 
* [protostar (arm variant)](https://github.com/VerSprite/exploit-exercises-arm)

https://en.wikipedia.org/wiki/Core_War


http://www.dynamorio.org/


LD_DEBUG=all LD_PRELOAD=./printhack.so hello 2>&1