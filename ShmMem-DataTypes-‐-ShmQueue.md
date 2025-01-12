# ShmQueue
This implements Queues and Prioritized Queues that may be shared between tasks and applications.
# Interface
## Creating a new Queue
```
_new(VarStorage As Variant, Optional VirtAddressOrTag As Variant = CPointer(0),
       GlobalValue As Boolean = False, Tag As String = "",UsePriority as boolean = true)
```
* VarStorage        - the memory block you wish to create the array in.
* Virtual Address | Tag
* * Virtual address  - if = 0 then a new list is created, else an new reference instance of the list at virtual address is created.
* * Tag              - if found creates a new reference instance.
* UsePriority       - The queue will use a priority when adding or removing elements to the queue
* * When specifies then the priority must be specified when the element is added to the queue

Queues may be referenced or created in one of three ways
* Creating a new Queue
```
 dim myMem as new ShmMem("mymem")
    with mymem
       ' use mymem for storage, virt address = 0 new list, global yes, tag, And priority
       Dim MyQueue as new ShmList(mymem,0,true,"this list",true) 

       ' use mymem for storage, virt address = 0 new list, global yes, tag, priority sorting
       !a = new ShmList(mymem,0,true,"this list",true)          
    end with
```
* Create a new reference to a Queue
```
 dim myMem as new ShmMem("mymem")
    with mymem
       Dim MyQueue as new ShmQueue(mymem,"this list") ' use mymem for storage, find this tag
       !a = new ShmQueue(mymem,"this list")           ' use mymem for storage, find this tag
       Dim ByAddr as new ShmQueue(MyMem,virtAddress)  ' Use mymem for storage, Reference address = virtual address
    end with
```
The form using the virtual address is mostly used internally.

## Iteration through the list
for next and for each  are supported for lists. Iteration occurs from the top of the Queue to the bottom. When priority is used then the top is the lowest priority number and bottom is the highest priority number. The value of the entry is returned for each iteration, and the key is set to the entry index value. Key_ExtendedID is set to the extended id value. Key_Tag is set to the entry tag value. The key_ExtendedID is the value of the priority assigned to the queue element.

Key_Dlist contains a pointer to the current entry data structure.
```
    for each v as variant in mylist
       print v,key,key_ExtendedID,Key_Dlist,Key_Tag
    next
    for i as integer = 0 to myList.max
       print v,key,key_ExtendedID,Key_Dlist,Key_Tag
    next
```