Attacking the heap is a little different from a normal stack overflow attack. This is because generally the heap will not contain code or things like the return address of a function. 

Heap attacks therefore often need to first modify pointers present in the heap to point to a different place and override data located there (e.g. make a pointer in the heap point to the GOT table and overwrite a function pointer stored there).

# how2heap

Turorial/experiments on exploiting the gnu libc malloc (pt malloc) implementation.

https://github.com/shellphish/how2heap

# villoc 
and view the heap using ltrace and [villoc](https://github.com/wapiflapi/villoc)

![](https://i.imgur.com/aUV6zpS.png)



and understand gnu libc malloc thanks to esanfelix

# libheap

https://github.com/cloudburst/libheap

![](https://i.imgur.com/I54A6mD.png)