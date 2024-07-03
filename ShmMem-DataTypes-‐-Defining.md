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
        Inc ListHead.RefCount                   '  represents the number of refrences to this entry
        vEntry.Value = ListHead.Address         '  Assign this to the variable
    Endif
End
```
## Creation/Refrence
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
        ListHead.sema = VarMem.Alloc(64)
        ListHead.UsePriority = False
        ListHead.Value = 0
        ListHead.tag = Byte[].FromString(tag)
        SemAddress = varmem.RealDataAddress(ListHead.sema)
        result = sem_init(SemAddress, 1, 0)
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
