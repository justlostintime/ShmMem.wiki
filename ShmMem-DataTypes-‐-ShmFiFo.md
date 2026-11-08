# ShmFiFO
This implements a First in First out Queue that may be shared between tasks and applications. This inherits the List data type and re-implements POP interface to always returns the oldest(first added) element on a list.

# Interface
## Creating a new FiFo
```
_new(VarStorage As Variant, Optional VirtAddressOrTag As Variant = CPointer(0),
     GlobalValue As Boolean = False, Tag As String = "", UsePriority As Boolean = True)
```
* VarStorage        - the memory block you wish to create the array in.
* Virtual Address | Tag
* * Virtual address  - if = 0 then a new list is created, else an new reference instance of the list at virtual address is created.
* * Tag              - if found creates a new reference instance.
* UsePriority       - Defaults to True. Kept with the list, see the UsePriority property.

Lists may be referenced or created in one of three ways
* Creating a new FiFo
```
 dim myMem as new ShmMem("mymem")
    with mymem
       Dim MyFiFo as new ShmFiFo(mymem,0,true,"this list") ' use mymem for storage, virt address = 0 new list, global yes, tag
       !a = new ShmFiFo(mymem,0,true,"this list")          ' use mymem for storage, virt address = 0 new list, global yes, tag
    end with
```
* Create a new reference to a FiFo
```
 dim myMem as new ShmMem("mymem")
    with mymem
       Dim MyFiFo as new ShmFiFo(mymem,"this list") ' use mymem for storage, find this tag
       !a = new ShmFifo(mymem,"this list")          ' use mymem for storage, find this tag
       Dim ByFiFo as new ShmFiFo(MyMem,virtAddress) ' Use mymem for storage, Reference address = virtual address
    end with
```
The form using the virtual address is mostly used internally
## Iteration through the FiFo
for next and for each  are supported for lists. Iteration occurs from the top of the list to the bottom. The value of the entry is returned for each iteration, and the key is set to the entry index value. Key_ExtendedID is set to the extended id value. Key_Tag is set to the entry tag value.
Key_Dlist contains a pointer to the current entry data structure.
```
    for each v as variant in myFiFo
       print v,key,key_ExtendedID,Key_Dlist,Key_Tag
    next
    for i as integer = 0 to myFiFo.max
       print v,key,key_ExtendedID,Key_Dlist,Key_Tag
    next
```

## Properties 
### see List data type for Common properties

## Methods
## See List type for common methods

## Re-implemented methods
### POP()
Returns the oldest element on the list/queue