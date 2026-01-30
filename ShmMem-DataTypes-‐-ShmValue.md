Stores a single value onto the heap, without a Symbol table reference. Is managed by the user. A tag may be added and it is possible to reference the value by the tag name. This is the fastest access time when using the value, no checks no locks.

```
dim a as new shmValue(MyMem,100)
```