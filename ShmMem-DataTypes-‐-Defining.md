Shared memory datatypes are essentially interfaces to structures stored in the allocated memory block.
ShmMem datatypes must have the following methods and properties.

## Initialization
_init is required to register the class as a datatype. Each assigned value must be unique.
```
Static Public cShmList As Integer = 20             '' The Constant identifying this class 
                                                   ''   name must not be a valid gb datatype integer
Static Public cShmListEntry As Integer = 21        '' The entry in a ShmList object type

Static Public Sub _init()
    ShmVarStorage.DefineClass("ShmList", cShmlist)
    ShmVarStorage.DefineClass("ShmListEntry", cShmlistEntry)
End
```
## Assignment
_Assign is required in order to allow the data structures to be assigned to the object. A Dpointer is passed to the object with the virtual address
of the data structure associated with this datatype. This example is from the ShmList data type.
```
Public Sub _Assign(VEntry As DPointer)
    If listhead = Null Then
        vEntry.value = Null                     ' if the listhead is valid then continue
    Else
        Inc ListHead.RefCount                   '  represents the number of references to this entry
        vEntry.Value = ListHead.Address         '  Assign this to the variable
    Endif
End
```
## Creation/Reference
_new is required to create a new structure or to instantiate the object from the virtual address of an existing dpointer. This example is from the ShmList datatype. In this example it is also possible to reference an existing dpointer by the tag assigned to it.
```
Public Sub _new(VarStorage As Variant, 
                Optional VirtAddressOrTag As Variant = CPointer(0), 
                GlobalValue As Boolean = False, Tag As String = "")

    Dim Result As Integer = 0
    Dim VirtAddress As Pointer = 0

    If Object.Class(VarStorage).name == "ShmMem" Then
        VarMem = VarStorage.MyVarMem
    Else
        VarMem = VarStorage
    Endif

    Dim RealPtr As Pointer
    If TypeOf(VirtAddressOrTag) = gb.string Then
        VirtAddress = LocateByTag(VirtAddressOrTag)
        If VirtAddress = Null Then
            Error.Raise("List / Queue : locate by tag " & Quote(VirtAddressOrTag))
        Endif
    Else
        VirtAddress = VirtAddressOrTag
    Endif

    If VirtAddress = 0 Then
        ListHead = NewEntry()
        VirtualAddress = ListHead.Address
        ListHead.type = SetHeadType
        ListHead.Global = GlobalValue
        ListHead.sema = VarMem.Alloc(64)                        ' 64 bytes: ShmLock aligns the 40 byte mutex inside them
        ListHead.UsePriority = False
        ListHead.Value = 0
        ListHead.tag = Byte[].FromString(tag)
        SemAddress = varmem.RealDataAddress(ListHead.sema)
        If Not ShmLock.Init(SemAddress) Then Error.Raise("ShmList: " & ShmLock.LastError)   ' the robust mutex, see ShmLock
    Else
        VirtualAddress = VirtAddress
        RealPtr = VarMem.RealAddress(VirtAddress)
        ListHead = RealPtr
        SemAddress = varmem.RealDataAddress(ListHead.sema)
        Me.lock()
        Inc ListHead.RefCount
    Endif
    Me.unlock()

End
```
## Locking and Tasks
A datatype that has its own lock reserves 64 bytes in the shared memory and uses the ShmLock module:
* ShmLock.Init(Address) As Boolean - makes the mutex, False when it fails, ShmLock.LastError says why.
* ShmLock.Take(Address, Seconds, "what") As Integer - 0 locked, 1 locked after the holder died, -1 not locked (raise ShmLock.LastError).
* ShmLock.Give(Address) - release.

Keep a lock depth with the pid that owns it, so a forked Task starts without the lock. Remember the pid that made the
object in _new, and do nothing in _free when it differs: a Task ending must not change counts in the shared memory
that belong to its parent.

## Addressing
UserPtr is required by each datatype to return a data structure pointer to the real memory address of the corresponding data structure at the specified virtual address.
this example is from the ShmList datatype.
```
Static Public Sub UserPtr(vvarmem As ShmVarStorage, VirtAddr As Pointer) As Dlist
    If VirtAddr <= 0 Then Return Null
    Dim RealPtr As Pointer = vVarMem.RealAddress(VirtAddr)
    Return RealPtr
End
```
## Convert Virtual Address to Object
asObject Each class must be able to provide an interface which can convert a virtual address into an instantiated Object of its own class. This example is from the ShmList data type.
```
Static Public Sub AsObject(vvarmem As ShmVarStorage, VirtAddr As Pointer) As ShmList
    Return Object.New(vVarMem.GetTextType(cShmList), [vvarmem, VirtAddr])
End
```
