# ShmQueue
This implements Queues and Prioritized Queues that may be shared between tasks and applications.
# Interface
## Creating a new Queue
### _new
```
_new(VarStorage As Variant, Optional VirtAddressOrTag As Variant = CPointer(0),
       GlobalValue As Boolean = False, Tag As String = "",UsePriority as boolean = true)
```