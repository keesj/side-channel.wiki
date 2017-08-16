Valgrind is a pretty nice set of tools to perform dynamic analysis
(find memory leaks and such).

From an exploitation / reverse engineering point of view it offers nices insights in what a binary is doing. 

```
valgrind --tool=callgrind --dump-instr=yes ./mybinary 0123456789abcdef
kcachegrind callgrind.out.11921
```