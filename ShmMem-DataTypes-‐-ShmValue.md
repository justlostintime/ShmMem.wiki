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
dim a as new ShmValue(MyMem,"userValueTag")  ' get a reference to the other tasks value
a.value=100
```

## Constructor parameters
* VarStorage        - the ShmMem (or its memory pool) to create the value in, or a stream to read the value from.
* VirtAddressOrTag  - 0 creates a new value, a tag finds the value created with that tag, a virtual address refers to the value there.
* Tag               - the tag of a new value.
* vValue            - the first value of a new value.

## Properties
### MemoryPool
Returns the ShmVarStorage memory pool the value belongs to.
### RealAddress
Returns the real address of the value header.
### RealDataAddress
Returns the real address of the data header.
### Tag
Read or write the tag of the value.
### Type
Returns the datatype ShmValue (29), not the type of the value stored.
### Value
Read or write the value.
### VirtAddress
Returns the virtual address of the value header.

## Methods
### Free
* Free()
Frees the value and its storage.
### List - Static
* ShmValue.List(VarStorage As Variant) As ShmValue[]
Returns all the values in the memory block.
### LocateByAddress
* locateByAddress(Virt As Pointer) As Pointer
Checks that Virt is the virtual address of a value in the shared memory: returns it when it is, Null when not.
