# ShmFiFO
This implements a First in First out Queue that may be shared between tasks and applications. This inherits the List data typw and re-implements POP interface to always returns the first element on a list.

# Interface
## Creating a new Fifo
```
_new(VarStorage As Variant, Optional VirtAddressOrTag As Variant = CPointer(0),
     GlobalValue As Boolean = False, Tag As String = "")
```
* VarStorage        - the memory block you wish to create the array in.
* Virtual Address | Tag
* * Virtual address  - if = 0 then a new list is created, else an new reference instance of the list at virtual address is created.
* * Tag              - if found creates a new reference instance.

Lists may be referenced or created in one of three ways
* Creating a new list
```
 dim myMem as new ShmMem("mymem")
    with mymem
       Dim MyFiFo as new ShmFifo(mymem,0,true,"this list") ' use mymem for storage, virt address = 0 new list, global yes, tag
       !a = new ShmFifo(mymem,0,true,"this list")          ' use mymem for storage, virt address = 0 new list, global yes, tag
    end with
```
* Create a new reference to a Fifo
```
 dim myMem as new ShmMem("mymem")
    with mymem
       Dim MyFiFo as new ShmFiFo(mymem,"this list") ' use mymem for storage, find this tag
       !a = new ShmFifo(mymem,"this list")          ' use mymem for storage, find this tag
       Dim ByFifo as new ShmFifo(MyMem,virtAddress) ' Use mymem for storage, Reference address = virtual address
    end with
```
The form using the virtual address is mostly used internally
## Iteration through the Fifo
for next and for each  are supported for lists. Iteration occurs from the top of the list to the bottom. The value of the entry is returned for each iteration, and the key is set to the entry index value. Key_ExtendedID is set to the extended id value. Key_Tag is set to the entry tag value.
Key_Dlist contains a pointer to the current entry data structure.
```
    for each v as variant in myFifo
       print v,key,key_ExtendedID,Key_Dlist,Key_Tag
    next
    for i as integer = 0 to myFifo.max
       print v,key,key_ExtendedID,Key_Dlist,Key_Tag
    next
```

## Properties 
### see List data type for Common properties

## Methods
## See List type for common methods

## Re-implemented methods
### POP()
Returns the element on top of the list/queue