ShmMem data types are implemented as pointers to data structures contained in the shared memory area. Instantiation is done as a pointer internally used by the gambas class interface to the datatype.<br> 
Internally each type implements a number of specific methods which allows the object to be handled in a similar way to Gambas's built in data types
Each Data Type is assigned an integer type value. These type values are used in the same way as gambas' datatype but are assigned values higher than those used by gambas. Shm datatypes may be assigned to a symbol or not. Individual tasks and apps may access these type through the symbol table when assigned or by the Tag associated with the object when it was created. When creating these datatype you must specify which shared block to associate the object to.

For example the following list is used by the included datatypes:
* ShmList       = 20
* ShmListEntry  = 21
* ShmFiFo       = 22
* ShmFifoEntry  = 23
* ShmFiLo       = 24
* ShmFiloEntry  = 25
* ShmQueue      = 26
* ShmQueueEntry = 27
* ShmArray      = 28
* ShmValue      = 29
* Native object = 128 (ShmClass, a prototype)

Each Shm dataype must implement an _init() to register the class as an internal shm class.<br>
For example:
```
Static Public Sub _init()
    ShmVarStorage.DefineClass("ShmList", cShmlist)
    ShmVarStorage.DefineClass("ShmListEntry", cShmlistEntry)
End
```
### Example: Using shm types
```
' Task 1
dim mymem as new shmmem("MyMemBlock")
with mymem
   dim mylist as new ShmList(mymem,0,true,"this list") ' use mymem, 0= create new dpointer, global value, tag
   mylist.add("this message",5677,"entry tag")         ' add an entry with extended id, and tag
   !a = mylist                                         ' add a symbol table entry for this list
   dim sameList as new ShmList(mymem,"this list")      ' Points to the same list in shared mem
   print Samelist.first                                ' outputs "this message"
   dim againList as new ShmList(mymem,myList.address)  ' again the same list. This interface is used mostly internally
   print againList.first                               ' outputs "this message"
   print !a.first                                      ' outputs "this message"
end with 
```
In Another running task/app:
```
'Task 2
dim mymem as new shmmem("MyMemBlock")
with mymem
   dim sameList as new ShmList(mymem,"this list")      ' Points to the same list in shared mem
   print Samelist.first;;SameList.tag                  ' outputs "this message this list"
   print !a.first;;!a.tag                              ' outputs "this message this list"
end with
```
### Example: Defining Types
Many more examples can be found in the ShmMem Project files

```
' Gambas class file

Export

''' Implements a first in first out Queue in shared memory

Inherits ShmList

Static Public cShmFiFo As Integer = 22            ''  Static type value Assigned to this Shm class - 22
Static Public cShmFiFoEntry As Integer = 23       ''  The entry in a ShmList object type - 23

Static Public Sub _init()

    ShmVarStorage.DefineClass("ShmFiFo", cShmFiFo)
    ShmVarStorage.DefineClass("ShmFiFoEntry", cShmFiFoEntry)

End

'' Convert the Virtual address to an actual list object
Static Public Sub AsObject(vvarmem As ShmVarStorage, VirtAddr As Pointer) As ShmList

    Return Object.New(vVarMem.GetTextType(cShmFiFo), [vvarmem, VirtAddr])

End

Public Sub Pop() As Variant

    Return Me.remove(0)

End
```
### Storing your own objects
Objects of your own Gambas classes can be stored too: inherit [ShmStorableClass](https://github.com/justlostintime/ShmMem/wiki/ShmStorableClass), or define _read and _write in the class.

### Notes on using Tags
While it is possible to add a TAG to many of the data types used by shared memory, referencing these TAGS can be very slow
when there is a large number of tagged memory segments. The program does a sequential search through the allocated memory blocks looking for the requested TAG.