# ShmList
This implements lists that may be shared between tasks and applications.
# Interface
## Creating a new list
### _new
```
_new(VarStorage As Variant, Optional VirtAddressOrTag As Variant = CPointer(0),
     GlobalValue As Boolean = False, Tag As String = "")
```