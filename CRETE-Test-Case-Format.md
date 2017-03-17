Each invocation of ‘crete_make_symbolic’ registers another ‘element’ to the test case, in the order of invocation.

Format:
[4 bytes: number of elements]

[4 bytes: element-0 name size][N bytes: element-0 name][4 bytes: element-0 data size][M bytes: element-0 data]

Element-1,element-2,…,element-n follow directly in the same pattern.
