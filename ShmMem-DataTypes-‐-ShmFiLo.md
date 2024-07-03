# ShmFiLo
This implements First in Last Out queues that may be shared between tasks and applications.
# Interface
## Creating a new  FiLo
```
_new(VarStorage As Variant, Optional VirtAddressOrTag As Variant = CPointer(0),
     GlobalValue As Boolean = False, Tag As String = "")
```