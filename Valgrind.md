Valgrind is a pretty nice set of tools to perform dynamic analysis
(find memory leaks and such).

From an exploitation / reverse engineering point of view it offers nices insights in what a binary is doing. 

```
valgrind --tool=callgrind --dump-instr=yes ./mybinary 0123456789abcdef
kcachegrind callgrind.out.11921
```

In the example bellow you see kcachegrind executed on a binary. 
![kcachegrind running](https://raw.githubusercontent.com/keesj/side-channel/master/contents/kcachegrind.png)