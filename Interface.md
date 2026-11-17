# Description
   The class object is created by the following calls. The Shared memory segments will be deleted after the last App/task accessing it closes. The Segments are closed by the individual app/task when the last object reference is deleted. Within the shared segment memory is accessed and read through a virtual address space. This allows the relocation of the segment during program execution. An Application can create an number of Shared memory segments, each having it's own Symbols and storage memory.

# Interface
## Creating a new Shared memory segment
A memory segment may be created in a number of ways, By name or Just local to The app and its tasks.

## Named Memory
Shared named memory segments may be created and accessed by using the Assigned name by all application having the correct permissions. The named segments are created at the time of instantiation of the ShmMem class. Two Actual named segments are created the symbol table and the variable memory storage area. The default Size being 20MB.

### Definition Long
MyMemory = ShmMem(Memory_Length, Segment_name, Number_Of_Symbols,Locking_timeout, isExecutable , setPermissions )
* Memory Length     - Defaults to 20000000 bytes (20 MB). This is the length of the variable memory made available to users program
* Segment Name      - This is a string used to name the segment. Two actual segments will be created SegName_Data, SegName_Symbols
* Number of Symbols - Defaults to 8000. This is the maximum number of symbols supported by the allocated memory segment.
* Locking timeout   - Defaults to 0.1. Kept in the memory block (LockTimeout) and used by ExclusiveTimeout. The normal memory lock waits up to 30 seconds for a live holder, see [Locks](#locks-processes-and-errors).
* isExecutable      - Defaults to false. This will allow the loading of binary blobs, and execution of those blobs. Intended for JIT. See [Executable Blocks](https://github.com/justlostintime/ShmMem/wiki/Executable-Blocks)
* setPermissions    - Integer value used to set the permissions for the created segment. Defaults to &O660.or &0770 if executable

The number of symbols and locking timeout are optional for the call to create the class.

### Definition Short
MyMemory = ShmMem("Segment_name")
* Segment Name      - This is a string used to name the segment. Two actual segments will be created SegName_Data, SegName_Symbols
The segments created will assume the defaults listed above. In most cases this will be more than needed by most uses.

## Unnamed Memory
Unnamed memory segments may be shared by all tasks and the app creating it.

### Definition Long
MyMemory = new ShmMem(Memory Length, "", Max Number of symbols, LockTimeOut, isExecutable , setPermissions )
* Memory Length     - Defaults to 20000000 bytes (20 MB). This is the length of the variable memory made available to users program
* Segment Name ""   - Left Blank indicates unnamed segments
* Number of Symbols - Defaults to 8000. This is the maximum number of symbols supported by the allocated memory segment.
* Locking timeout   - Defaults to 0.1. Kept in the memory block (LockTimeout) and used by ExclusiveTimeout. The normal memory lock waits up to 30 seconds for a live holder, see [Locks](#locks-processes-and-errors).
* isExecutable      - Defaults to false. This will allow the loading of binary blobs, and execution of those blobs. Intended for JIT. See [Executable Blocks](https://github.com/justlostintime/ShmMem/wiki/Executable-Blocks)
* setPermissions    - Integer value used to set the permissions for the created segment. Defaults to &O660.or &0770 if executable.

Everything is optional  number of symbols and locking timeout are optional for the call to create the class.

### Definition Short
MyMemory = new ShmMem
The segments created will assume the defaults listed above. In most cases this will be more than needed by most users.

## Namespaces
A namespace is another named segment reached through the variable name. `ns?x` is the variable `x` in the namespace `ns`, and `a?b?x` is `x` in the namespace `b` of the namespace `a`.

* Resolving always starts at the ShmMem it is called on, and each segment strips its own part of the name: `root["a?b?x"]` goes to `a`, which resolves `b?x`.
* A name with no namespace or the segment's own name (`"root?x"` on the segment `root`) is in the segment itself. A name can not start with `?`, Gambas reads a leading `?` as Print, so `"?x"` raises an error.
* Each namespace is a full named segment, `Name_Data` and `Name_Symbols`. Segment names are global: the namespace `b` of `a` is the segment `b`.
* A program creates the namespaces it owns with NewNameSpace. When a name uses a namespace the object does not have yet, the segment of that name is opened if it exists, with the sizes it was made with. A lookup never creates a segment, an unknown one raises "Unknown Namespace: name".
* Every call that takes a symbol name accepts a namespaced name: `[]`, Exist, Remove, Free, VarPtr, VarEntryPtr, RealAddress, RealDataAddress, SaveVar, LoadVar, Notify, NotifyStop, NotifyQ, WaitFor, WaitForValue, WaitValueChange and Variables("ns?*"). Gambas allows `?` in a name, so `MyMemory!ns?name` and `MyMemory.ns?name` work as well as `MyMemory["ns?name"]`.
* A list, array or value lives in the segment it was made in. Make it with the namespace object, `New ShmList(MyMemory.NameSpace("ns"))`, storing one made in another segment raises an error. Gambas arrays assigned to `MyMemory["ns?x"]` are made in the namespace.
* A symbol name can not contain `?`.
* Close closes the namespaces the object opened. A segment the program already had open as its own ShmMem is used as the namespace, and is left to the program to close.

```
Shop = New ShmMem(2000000, "shop")
Shop.NewNameSpace(2000000, "orders")
Shop.NewNameSpace(1000000, "orders?open")      ' open is a namespace of orders
Shop["orders?open?count"] = 1
Shop!orders?open?count = 2                     ' the same variable
Print Shop.NameSpace("orders")["open?count"]   ' resolving starts at orders
Shop.Notify("orders?open?count", Me)           ' calls count_Changed("orders?open?count", value, timedout)
```
See the example NameSpaceExample.

### NewNameSpace
* NewNameSpace(Memory_Length, Segment_name, Number_Of_Symbols, Locking_timeout, isExecutable, setPermissions) As ShmMem
* NewNameSpace("Segment_name") uses the default sizes.
* Creates the segment, or opens it when it exists, and adds it to the namespaces of this object. Returns its ShmMem.
* Segment_name may be a path: "a?b" makes b a namespace of the namespace a.
* A segment this process already has open is used, not opened again.
* Raises an error when this object already has that namespace, for a blank name, and for the object's own name.

### NameSpace
* NameSpace("Segment_name") As ShmMem
* Returns the namespace, Null when it is unknown. Takes a path "a?b". Opens an existing segment like any lookup.

### NameSpaceExist
* NameSpaceExist("Segment_name") As Boolean

### RemoveNameSpace
* RemoveNameSpace("Segment_name")
* Removes the namespace from this object and closes it when this object opened it. The segment stays while another process or object has it open.

### GetNameSpace
* GetNameSpace("a?b?x") As Variant[]
* Returns [the ShmMem holding the variable, the variable name without namespace], here [b, "x"].

## Interface Calls
### Variables
* Variables(Optional Filter As String = "*", Optional Recursive As Boolean = False) As String[]
* The names that match Filter. "ns?*" lists the namespace ns, the names are returned as ns?name. A `?` in Filter is the namespace separator, not a wildcard.
* Recursive - the namespaces are listed too, as ns?name. The filter matches the name inside its namespace.

### Clear
* Clear(Optional ListToIgnore As String[] = Null, Optional Recursive As Boolean = False)
* Removes every variable except the # control variables and the names matching a pattern of ListToIgnore.
* Recursive - the namespaces are cleared too, with the same patterns.

### Alloc
* Alloc(Size_needed) as Pointer
* Allocates a memory segment returning the virtual memory address to be used for the memory access.

### Close - Close and release shared memory resources
* Close()
* Close the shared memory segment when the application is exiting. This is required to prevent circular and unreleased memory blocks.

### Exist
* Exist("Symbol_Name") as boolean
* Tests for the existence of the symbol name requested returning true of false as appropriate.

### ForceDelete - Static 
* ForceDelete()
* This interface will force the deletion of old shared memory segments. Be careful as it will leave other tasks in a bad state.
* This is a class static function and does not require that an instance be created.

### Free Symbol/Virtual Memory
*  Free("Symbol_Name")
> *  Free the symbol name, from the Symbol table and release all allocated memory used by the symbols value.
*  Free(Virtual Address)
> * Free the virtual memory value, or allocated memory

### Get List Type - Static
* GetListType(VariableMemory, DataType) as Variant[]
* Returns a list of all allocated memory blocks of the provided memory type.
* This is a class static function and does not require that an instance be created.

### Get Memory Segment - static
GetMemorySegment(Signature) as shmmem
*  Look for the correct signature and return the appropriate shmmem object
*  if not found then return the default shmmem memory object which is the first one defined.
*  if no default set then return null if not found
*  Locate a shared memory block by signature as an object
*  This will be used by the _read functions in the Shm Classes to locate the correct memory block in which to instantiate the shmclass

### GetObjectClass - Static
* GetObjectClass(object) as class
* Returns an instance of the class of the object.
* This is a class static function and does not require that an instance be created.
* This is needed because modules return a class of class and require processing to get the actual class for the module.

### Load Mem Image
* LoadImage(optional "File_Name", optional Merge, optional Recursive)
* Recursive - each namespace the object has is loaded from File_Name.namespace when that file exists. The namespaces must be created or opened first.
* Reads and loads/merges the image into shared memory.
* Error are reported during the load
* The image must have been saved by the SaveImage call
* If the file name is not provided then ApplicationName.image is used.

### Load Variable
* LoadVar("Symbol File path/Name", optional "Symbol Rename")
* "Symbol File path/Name" - Opens the the file and creates the updated/new symbol entry and value.
* Defaults to an name.extension of Name.var. by default used the base name of the file as the symbol name.
* optional "Symbol Rename" - The symbol will be created with this name not the base name of the file.
* "ns?name" loads it as name into the namespace ns, "ns?" loads it into ns under the name saved in the file.

### Notify on Change of specific variable
* Notify("Symbol Name",ObjectToCall, Optional "Method to to call", Timeout As Float, "64 char tag name")
* "Symbol Name"       - The name of the symbol to be watched.
* Object to be called - The method default method is "SymbolName_notify"
* Optional Method To Call - this over rides the default Method name.
* Timeout - The time to wait for a variable change. Defaults to 0 = wait forever
* An application or task may request more than one notification for the same Symbol.
* event calls have the format myvar_notify(SymbolName, NewValue, IfTimedOut)
>> SymbolName - the name of the symbol which changed<br>
>> NewValue   - The new value of variable<br>
>> IfTimedOut - A true or false value<br>
* For a namespaced name, "ns?x", the event gets the name as it was asked, "ns?x". The default method uses the name without namespace: x_Changed.

### Notify Stop
* NotifyStop("Symbol Name",ObjectToCall, Optional "Method to to call", Optional "64 char tag name")
* This must be called with the same symbol, object, method and tag used in the notify call. This is because it is possible for an application to request notification more than once.
* Raises an error when there is no matching notify request for the symbol.
* See notify for details

### Notify on Change of any variable
* Notify([true|false],ObjectToCall, Optional "Method to to call")
* True - turn on notifications of any change, False - turn Notification off.
* Object to be called - The method default method is "SymbolName_notify"
* Optional Method To Call - this over rides the default Method name of OnAny_change.
* event calls have the format myvar_notify(SymbolName, NewValue, IfTimedOut)
>> SymbolName - the name of the symbol which changed<br>
>> NewValue   - The new value of variable<br>
>> IfTimedOut - A true or false value - not actually used here, but for constancy<br>

### Notify Get Queue
* NotifyQ("Symbol name") as shmList
* Returns a list of all tasks apps waiting for a symbol to change

### Notify On New Symbol
* NotifyOnNew(EnableDisable, ObjectToCall, Optional "Method to to call", Optional "NameSpace")
* NameSpace - watch that namespace instead of this segment, the names reported are NameSpace?name. NotifyOnAny and NotifyOnRemove take it too.
* Creates a notification when ever a new symbol is created.
* Enable/Disable - Enable = true, disable = false
* The default method is OnNew_Created(SymName, Value, TimedOut)


### Notify On Remove Symbol
* NotifyOnRemove(EnableDisable, ObjectToCall, Optional "Method to to call")
* Creates a notification when ever a symbol is Removed/Deleted.
* Enable/Disable - Enable = true, disable = false
* The default method is OnRemove_Created(SymName, Value, TimedOut)

### Print
* Print(Optional Recursive As Boolean = False)
* list the Symbols in the symbol table, Recursive lists each namespace after it
```
Symbol Table Listing
MaxLength = 3, Available Slots = 7990, Occupied Slots = 3,
Collisions = 0, Search Retry count = 0
Last Updated 0.002051937000942, Phy Address 7322AC23F000
   97:a                         : @00000005A6, Len       32, *Integer       , Value = 1
   98:b                         : @00000005C6, Len       32, *String        @00000005E6, Blk   1036, Len     12, Value=hello worl
 7706:#onnew                    : @0000000030, Len       32, *String        @0000000050, Blk   1062, Len     38, Value=Holding Qu
```

### Print All Info
* PrintAllInfo()
* Print Symbol info and Raw Storage memory
```
***************************************** Full Memory Info ***************************************************
Default Memory Size 20MB, Max Symbol Table entries 8000, Default Timeout 0.1


Symbol Table Listing
MaxLength = 3, Available Slots = 7990, Occupied Slots = 3,
Collisions = 0, Search Retry count = 0
Last Updated 0.003240845006076, Phy Address 7F0D746A3000
   97:a                         : @00000005A6, Len       32, *Integer       , Value = 1
   98:b                         : @00000005C6, Len       32, *String        @00000005E6, Blk   1036, Len     12, Value=hello worl
 7706:#onnew                    : @0000000030, Len       32, *String        @0000000050, Blk   1062, Len     38, Value=Holding Qu


Memory Address : 7F0D7481B000
Memory Length  : 2000112 2000112
Data Address   : 7F0D7481B070 As Offset from Start Of Shared Memory Segment  000000070
Data Length    : 2000000 2000000
Header Length  : 112
Sem Lock Addr  : 7F0D7481B000
Lock TimeOut   : 0.1 0.1
New Mem Block  : True
Memory Handle  : No Handle, Not Using Named Shared Memory

Start of mem        48, End of mem   1999999, Length 2000000
FreeList Head 2586
**** Mem Block List
@0000000030, Len       32, *String        @0000000050, Blk   1062, Len     38, Value=Holding Qu
@0000000050, Len     1102, StringData     Holding Qu
@000000049E, Len      168, ShmList        , Value = 1182, Ref
```
### Real Address from Virtual Address
* ReadAddress(VirtualAddress) as pointer
* Takes the virtual address within the shared segment and returns the real address
* This class uses virtual addresses to access shared memory

### Remove Symbol from symbol table
* Remove the symbol from the symbol table
* Notify any app/task waiting for removal of symbols

### Save Image
* SaveImage(Optional FileName As String = Application.name & ".image", Optional Recursive As Boolean = False)
* Saves a re-creatable copy of the Shared memory and symbol table to a file.
* Recursive - each namespace is saved too, into FileName.namespace, and its namespaces into FileName.namespace.namespace.

### Save Symbol
* SaveVar(VarName As String, Optional filename As String = "")
* VarName - the name of the symbol to save
* The default file name is the file base name with the .var extension Name.var
* Filename - overrides the default file name used.  which is the VarName.var

### Save Gambas Native Value as ShmMem Variable
* SaveNativeVar(Assigned_ShmMem_Name as string, Value as variant, FileName as string)
* Assigned_ShmMem_Name - the name of the ShmMem Symbol to associate with the value when loaded
* Value - the gambas native value to be saved as ShmMem formatted Value
* FileName = Overrides the default file name used - which is the Assigned_ShmMem_Name.var
* A namespace in the name is not saved, the namespace is chosen by LoadVar.

### Set full Paths
* SetPath(filePath As String, Optional defaultBaseName As String = "", defaultExtension As String = "") As String
* Returns the full path to a Variable or image file
* Applies defaults to the filename path and extensions
* The Default Path is set by the property DefaultDirectory

### Size of Value
* SizeOf(Value As Variant) As Long
* Returns the size of a Values storage
* Works with special Shared memory classes

### VarPtr
* {VarPtr}(SymName As String) As Variant
* Returns the virtual address of the symbols value
## Deprecated Functions
The functions below check the value in a loop. You should now use the NotifyOnNew, NotifyOnRemove and Notify calls instead.
Those are asynchronous: the program keeps running and receives an event.

The loop is not a busy wait: the pause between checks starts at 1 ms and doubles up to 50 ms, so a quick change is
seen at once and a long wait costs about 20 checks a second. A Timeout of 0 waits for ever.

### Waitfor
* WaitFor(SymName As String, Optional Timeout As Float = 0) As Boolean
* Wait for a symbol to be created, with a timeout. Returns True when it exists
* Old interface should use notifyOnNew instead

### Wait Specific Value
* WaitForValue(SymName As String, Value As Variant, Optional Timeout As Float = 0) As Boolean
* Wait for a symbol to have a specific value
* Old interface should use Notify instead

### Wait Value Change
* WaitValueChange(SymName As String, Value As Variant, Optional Timeout As Float = 0) As Boolean
* Wait for a value to change
* Old interface should use notify instead

## Locks, Processes and Errors
### Locks
* The memory block, every list/queue and every array have their own lock: a process shared, robust, recursive pthread mutex, made in the shared memory itself.
* A lock held by a process that ends or is killed is taken over by the next process that locks it, with a message on stderr: "a process ended while it held the lock of ..., recovered". What the dead process was changing may be half done.
* A process waits up to 30 seconds for a lock held by a live process (lists and arrays: the Wait_Time of Lock), then an error is raised: "Mutex race condition !!! : ..., another process held the lock for 30 s".
* Waiting does not use the processor: the waiters sleep in the kernel and are woken when the lock is released.
* A process may take the same lock more than once, each Lock needs its Unlock. A release of a lock that is not held is ignored.
* Segments made by a version before 2.3 use semaphores and can not be used: remove them with ForceDelete, or delete the segment files in /dev/shm, before starting.

### Tasks and fork
* A forked Task inherits the ShmMem objects of its parent. Objects remember the process that made them: when a Task ends, it does not change the use counts of the parent's segment, lists and values, and does not take over the parent's notify queue.
* Lock counts are kept per process, a Task starts with no lock held.

### Errors
* Errors are raised to the caller, the library does not stop or print and continue. Errors inside the library say "internal error" and where.
* Examples: a list Remove... of a value that is not there raises "Empty List - ...", an index past the end raises "Out Of Bounds", a full memory raises "Out Of Variable Memory".

