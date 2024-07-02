ShmMem data types are implemented as pointers to data structures contained in the shared memory area. Instantiation is done as a pointer internally used by the gambas class interface to the datatype.<br> 
Internally each type implements a number of specific methods which allows the object to be handles in a similar way to Gambas's built in data types
Each Data Type is assigned an integer type value. These type values are used in the same way as gambas' datatype but are assigned values higher than those used by gambas.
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

Each Shm dataype must implement an _init() to register the class as an internal shm class.<br>
For example:
```
Static Public Sub _init()
    ShmVarStorage.DefineClass("ShmList", cShmlist)
    ShmVarStorage.DefineClass("ShmListEntry", cShmlistEntry)
End
```


