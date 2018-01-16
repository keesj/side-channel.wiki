For many kind of exploitation you need to be able to genrate some payload / shell code to exploit a problem.

There are some tools to help you do this but to really understand how things work (and actually use the tools) it is best to have spent some time trying to write your own).

Resources

* http://docs.pwntools.com/en/stable/shellcraft/thumb.html
* https://azeria-labs.com/writing-arm-shellcode/
* radare2 ragg2

```
y8@hq:~/projects/exploit_exercises_arm/protostar/stack5$ cat test.s
.text
.globl _start
_start: //We start here
   movw	r3, #18504;  // r3= r3=0x4848
   movt	r3, #32; // r3= 0x00204848
   eor  r3, r3, #2752512	; 
   str	r3, [sp]
   movs	r0, #1 ; // STDOUT`
   mov	r1, sp
   movs	r2, #3 //3 bytes
   mov  r7, #4 //write system call
   swi 0
   mov  r0,#45
   mov  r7,#1
   swi  0

```

```
y8@hq:~/projects/exploit_exercises_arm/protostar/stack5$ cat com.sh 
#!/bin/sh
gcc -g -fPIC -nostartfiles -nostdlib test.s


gcc -fPIC -fPIE -pie -fpic -nostartfiles -nostdlib -Os -o test.s.o test.s
objcopy -j .text -O binary test.s.o out.text
rax2 -S < out.text
y8@hq:~/projects/exploit_exercises_arm/protostar/stack5$ ./com.sh 
483804e3203040e32a3823e200308de50100b0e30d10a0e10320b0e30470a0e3000000ef2d00a0e30170a0e3000000ef
```

```
/*

y8@hq:~/projects/exploit_exercises_arm/protostar/stack5$ ragg2-cc -a arm -x owne.c
gcc -fPIC -fPIE -pie -fpic -nostartfiles -nostdinc -include /home/y8/opt//include/libr/sflib/linux-arm-32/sflib.h -z execstack -fomit-frame-pointer -finline-functions -fno-zero-initialized-in-bss -o owne.c.tmp -S -Os owne.c
In file included from /home/y8/opt//include/libr/sflib/linux-arm-32/sflib.h:28:0,
                 from <command-line>:0:
/home/y8/opt//include/libr/sflib/linux-arm-32/sflib.h:92:32: warning: conflicting types for built-in function ‘exit’
 static inline _sfsyscall1(int, exit, int, status)
                                ^
/home/y8/opt//include/libr/sflib/linux-arm-32/sfsyscall.h:46:6: note: in definition of macro ‘_sfsyscall1’
 type name(type1 arg1) {      \
      ^
==============================
gcc -fPIC -fPIE -pie -fpic -nostartfiles -nostdlib -Os -o owne.c.o owne.c.s
/usr/bin/ld: warning: cannot find entry symbol _start; defaulting to 00000240
080000ea054901200722402379441f4600df00205d231f4600df70471000000048656c6c6f210a0004c09fe50cc08fe01cff2fe1d1ffffff

*/
int main() {
  char data[] = "Hi ";
  data[2] ^= 0x2a;
  write (1,data,3);
//  exit(0);
}

```