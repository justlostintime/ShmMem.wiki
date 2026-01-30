Stores a single value onto the heap, without a Symbol table reference. Is managed by the user. A tag may be added and it is possible to reference the value by the tag name. This is the fastest access time when using the value, no checks no locks.

## Interface on create
'' Value may be accessed or created, VirtAddressOrTag = 0 then create new Value
'' VirtAddressOrTag = "tagname" then look for and return variable with this tag
'' VirtAddressOrTag > 0 then return Value at this virtual address
'' VarStorage = type of stream  initialize from a file
Public Sub _new(Optional VarStorage As Variant = Null, VirtAddressOrTag As Variant = 0, Tag As String = "", vValue As Variant = Null)

## Creating the value
in process 1
```
dim mymem as new shmmem(100000,"MyShared")  ' create the shared heap space
dim a as new shmValue(MyMem,0,"userValueTag")
a.value="this string or something"

```
In process 2 to access the value
```
dim mymem as new shmmem(100000,"MyShared") ' get access to the named heap space
dim a as new(MyMem,"userValueTag")  ' get a reference to the other tasks value
a.value=100
```


