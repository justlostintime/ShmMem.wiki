# ShmList
This implements lists that may be shared between tasks and applications. This class is inherited by all other list/queue classes. Lists are doubly linked. Supports next and previous searches. Each entry may also be assigned an extended integer id and a Tag string. The entries are class ShmListEntry and all other list/Queue entries inherit this class. It is possible to search a list using the ExtendedID or the Tag for a specific entry.Lists are re-entrant, protected by a semaphore.

# Interface
## Creating a new list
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
### AllEntries
Returns an array with all the entries of the list, as ShmListEntry objects (Priority, Tag, Value).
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
### MemoryPool
Returns the ShmVarStorage memory pool the list belongs to.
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
### UsePriority
Returns True when the list/queue uses the priority (ExtendedId) of its entries. Set when the list is created.
### Type
Returns the type value of the list
### Value
Returns the virtual address of the list

## Methods
### Add
* add(Value As Variant, Optional ExtendedId As Long = 0, TagInfo As String = "")
Adds a new entry onto the end of the list.
ExtendedID provided a fast way of searching for a specific element when used
Taginfo is a text tag that can also be used to search for a specific entry

### AsDlistList
* AsDlistList() As DList[]
Returns a list of Dlist entrys, these are really pointers to the actual entry structure in shared memory

### Clear
* Clear()
Empty the list free all entries and values

### Copy
* Copy()
Returns a deep copy of the list

### Find
*  Find(value As Variant, Optional ReturnElement As Boolean = False) As Variant
Find a value in the list and return either the index of the value or the actual ListElement object.

### Find Extended Id
* FindExtId(Value As Long, Optional ReturnElement As Boolean = False) As Long
Find an Extend Iid  in the list and return either the index of the ID or the actual ListElement object.

### Find Tag
*  FindTag(Value As String, Optional ReturnElement As Boolean = False) As Variant
Locate the entry by the tag assigned to it. Returns the index or the element in the list.

### Find Virtual Address
* FindVirtAddress(VirtAddress As Pointer, Optional ReturnElement As Boolean = False) As Variant
Locate the list entry by its virtual address and return the index or the element in the list.

### Free
* Free(Optional OverRideGlobal As Boolean = False)
Delete the entire list, free values, entries and its lock. Override if the list is created as a global list that may not be deleted.

### Insert
* insert(Index As Long, value As Variant, Optional ExtendedId As Integer = 0, TagInfo As String = "")
Insert a value into the list at index, add the extendd ID and TagInfo if present

### Lock
* Lock(Optional Wait_Time As Float = 30.0, Auto_Recovery As Boolean = False) As Boolean
Lock the list. This is done automatically whenever the list constructs are accessed, the values are always locked when set or read.
Not required by the user in most cases.
* Wait_Time - how long to wait for a live process holding the lock, then an error is raised. A lock held by a process that ended is taken over.
* Auto_Recovery - ignored, kept for compatibility. It forced the lock open, even under a live holder.
* The same process may lock more than once, each Lock needs an Unlock.

### LocateByAddress
* locateByAddress(Virt As Pointer) As Pointer
Checks that Virt is the virtual address of a list in the shared memory: returns it when it is, Null when not.

### NewEntry
*  NewEntry(Optional Value As Variant = Null) As DList
Creates a new dlistentry in the shared memory and returns the class object wrapper. Does not add the entry to the list.
Used internally.

### Pop
* pop()
Removes and returns the last item on the list

### popInfo
* popInfo
Removes and returns the last entry from the list. Returns an entryInfo Object the format is 
```
Property Read Tag As String Use $Tag
Property Read ExtendedId As Variant Use $ExtendedID                           ' also referred to as priority
Property Read Value As Variant Use $Value

Public Sub _new(vValue As Variant, vExtendedID As Variant, sTag As String)

    $Tag = sTag
    $value = vValue
    $ExtendedId = vExtendedId

End
```
### Push
*  Push(value As Variant, Optional ExtendedID As Long = 0, TagInfo As String = "Push")
Pushes the value onto the end of the list.

### Remove
*  remove(Optional Index As Long = -1, WithReturn As Boolean = True) As Variant
Removes the index item from the list and optionally returns the value

### Remove By Value
*  RemoveByValue(vValue As Variant) As Variant
Removes the entry by Value; returns the value

###  Remove By Virtual address
*  RemoveByVirt(VirtAddress As Pointer) As Variant
Removes the element by virtual address; returns the value

###  Remove by extended Id
*  RemoveExtId(ExtendedId As Long) As Variant
Removes the element by its extended Id; returns the value

### Remove by tag 
* RemoveTag(sTag As String) As Variant
Removes the element with the matching tag; returns the value

### TextTree
* TextTree() as string
Returns a printable representation of the list tree.

### unlock
* Unlock() As Boolean
Unlocks the list structures. Returns False when this process did not hold the lock, the call is then ignored.







