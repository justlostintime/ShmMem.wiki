# ShmList
This implements lists that may be shared between tasks and applications. This class is inherited by all other list/queue classes. Lists are doubly linked. Supports next and previous searches. Each entry may also be assigned an extended integer id and a Tag string. The entries are class ShmListEntry and all other list/Queue entries inherit this class. It is possible to search a list using the ExtendedID or the Tag for a specific entry.

# Interface
## Creating a new list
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
       Dim MyList as new ShmList(mymem,0,true,"this list") ' use mymem for storage, virt address = 0 new list, global yes, tag
       !a = new ShmList(mymem,0,true,"this list")          ' use mymem for storage, virt address = 0 new list, global yes, tag
    end with
```
* Create a new reference to a list
```
 dim myMem as new ShmMem("mymem")
    with mymem
       Dim MyList as new ShmList(mymem,"this list") ' use mymem for storage, find this tag
       !a = new ShmList(mymem,"this list")          ' use mymem for storage, find this tag
       Dim ByList as new ShmList(MyMem,virtAddress) ' Use mymem for storage, Reference address = virtual address
    end with
```
The form using the virtual address is mostly used internally
## Iteration through the list
for next and for each  are supported for lists. Iteration occurs from the top of the list to the bottom. The value of the entry is returned for each iteration, and the key is set to the entry index value. Key_ExtendedID is set to the extended id value. Key_Tag is set to the entry tag value.
Key_Dlist contains a pointer to the current entry data structure.
```
    for each v as variant in mylist
       print v,key,key_ExtendedID,Key_Dlist,Key_Tag
    next
    for i as integer = 0 to myList.max
       print v,key,key_ExtendedID,Key_Dlist,Key_Tag
    next
```
## Properties
### Address
Returns the virtual address of the list head
### AllLists
Returns an array of every list in the shared memory as an array of ShmList[]
### ClassEntry
Returns the text name of the entry class for this list.Note when inherited returns text name of inheriting class.
### ClassList
Returns the text name of the class of this list type. Note when inherited returns text name of inheriting class.
### Count
Returns the number of entries in the list
### Debug
Turns on or off debug messages true or false
### First
Return the value of the first entry in the list
### Last
Returns the value of the last entry on the list
### Max
Returns the highest valid index
### Next
Returns the next element in the list
### Prev
Returns the previous entry on the list
### RefCount
Returns the number of refrences to this list
### Tag 
Read or set the value of this lists Tag
### Type
Returns the type value of the list
### Value
Returns the virtual address of the list





