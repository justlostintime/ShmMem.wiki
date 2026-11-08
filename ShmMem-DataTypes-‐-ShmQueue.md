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
* * When specifies then the priority must be specified when the element is added to the queue. 0 lowest priority

Queues may be referenced or created in one of three ways
* Creating a new Queue
```
 dim myMem as new ShmMem("mymem")
    with mymem
       ' use mymem for storage, virt address = 0 new list, global yes, tag, And priority
       Dim MyQueue as new ShmQueue(mymem,0,true,"this list",true) 

       ' use mymem for storage, virt address = 0 new list, global yes, tag, priority sorting
       !a = new ShmQueue(mymem,0,true,"this list",true)          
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
for next and for each  are supported for lists. Iteration occurs from the top of the Queue to the bottom. When priority is used then the bottom is the lowest priority number and top is the highest priority number. The value of the entry is returned for each iteration, and the key is set to the entry index value. Key_ExtendedID is set to the extended id value. Key_Tag is set to the entry tag value. The key_ExtendedID is the value of the priority assigned to the queue element.

Key_Dlist contains a pointer to the current entry data structure.
```
    for each v as variant in mylist
       print v,mylist.key,mylist.key_ExtendedID,mylist.Key_Dlist,mylist.Key_Tag
    next
    for i as integer = 0 to myList.max
       print v,mylist.key,mylist.key_ExtendedID,mylist.Key_Dlist,mylist.Key_Tag
    next
```
## Properties 
### See List data type for Common properties. There are no special properties for queues.
### Extended ID is used in queues to set the priority

## Methods
## See List type for common methods
### DeQueue(Optional priority as integer)
* priority - when specified seek the requested entry with given priority
Returns the next appropriate value from the queue, based upon priority or position as defined when the queue is created. If a priority is specified then fail if not found. Priority is from Highest to lowest(0)

### EnQueue((Value As Variant, Optional Priority As Integer = 0, TagValue As String = "")
* Value       - item to be stored into the queue.
* Priority    - Add this priority to the queue, if not specified then default to 0
* Tag         - text tag for this element
Adds the value to the queue as specified by the Priority.

### Exist(Priority As Integer)
* Priority - the priority to search the queue for
Check if a specific priority item exists on the queue, returns true of false

### SeekPriority(Priority As Integer, Optional bMatch As Boolean = False)
* Priority - the next element with this priority
* bMatch   - Return exact match or next higher match
* * true   - return when an exact match is found
* * false  - returns the exact or next higher match
Search for and return the entry from the queue matching the requested priority. The element is not removed from the queue.

## Re-implemented methods
### POP()
Returns same as Dequeue

### PUSH(Value As Variant, Optional Priority As Long = 0, TagInfo As String = "QPush")
Adds the same as enqueue, defaults the tag to "QPush"