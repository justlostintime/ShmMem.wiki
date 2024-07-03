# ShmFiFO
This implements a First in First out Queue that may be shared between tasks and applications.
# Interface
## Creating a new Fifo
```
_new(VarStorage As Variant, Optional VirtAddressOrTag As Variant = CPointer(0),
     GlobalValue As Boolean = False, Tag As String = "")
```