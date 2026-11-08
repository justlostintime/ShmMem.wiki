# ShmArray
This implements Static Arrays that may be shared between tasks and applications. Arrays may have up to 10 dimensions.
The size of an array is limited by the amount of memory created when the shared memory block is created. These are not Gambas arrays, When a gambas array is assigned to a shmmem variable it is converted to ShmMem array type. Be warned.

# Interface
## Creating a new Array
```
Public Sub _new(VarStorage As Variant, Optional SubscriptsOrVirtAddressOrTag As Variant,
                Tag As String = "")
```
* VarStorage        - the memory block you wish to create the array in.
* Subscript | Tag | Virtual address
* * Subscript       - an array of dimensions each being a long value **[10,10,10]** up to 10 dimensions.
* * Tag             - the tag assigned when the array was originally created. Returns a reference 
                    - object to that array.
* * Virtual Address - The virtual address of the array in memory. Returns a reference object to the array.
* Tag               - A tag added to the array when originally created.

Arrays may be created or referenced in three ways:
* Creating a new array
```
    dim myMem as new ShmMem("mymem")
    with mymem
       dim myarray as new ShmArray(myMem,[10,10,10],"This Array Tag")
       myarray[0,0,0] = "this message"
    ' or
       !a = new ShmArray(myMem,[10,10,10],"This Array Tag")
       !a[0,0,0] = "that message"
    end with
```
* Accessing an array in memory
```
    dim myMem as new ShmMem("mymem")
    with mymem
       dim myarray as new ShmArray(myMem,"This Array Tag")
       print MyArray[0,0,0]                ' outputs "this message"
    ' or
       print !a[0,0,0]                     ' outputs "that message"
    end with
```
If you know the virtual address of the array you can access it using that address. This is mostly used internally.
```
    dim myMem as new ShmMem("mymem")
    with mymem
       dim myarray as new ShmArray(mymem,virtaddress)
       print MyArray[0,0,0]                               ' outputs "this message"
    end with
```
## Iteration through an array
For - next is supported for array data types. The array is iterated through in a linear fashion.The value is returned and the key is set to the subscript array reference in multi dimensional arrays. The key is an array of long values as subscripts to the returned value. The values are returned column by column . eg array def [3,3,3] then order is  [0,0,0], [1,0,0], [2,0,0], [0,1,0], [1,1,0], [2,1,0] .....[2,2,0],[2,2,1] [2,2,2]

```
        for each v as variant in MyArray
            print v,myarray.key
        next
```
Of course there is always the old iteration through each subscript manually.
```
        With MyMem
          Dim cc As Shmarray = !a.Copy("A good Copy")
          For ia = 0 To !a.submax[0]
              For ib = 0 To !a.submax[1]
                  For ic = 0 To !a.submax[2]
                      Print "By Element address["; ia;; ib;; ic; "]";; !a[ia, ib, ic];; cc[ia, ib, ic]
                  Next
              Next
          Next
        end with
```
## Properties
### Address
Returns the virtual address of the Data Portion of the array
### Bounds
Returns the dimensions of the array, the same as Dimensions.
### Count
Returns the total number of elements in the array
### Default
Returns or sets the default value for entries not yet set to a value.
The array will not use memory to store the default value, it will be returned when ever an empty array element is refrenced.
### Dimensions
Returns a long array of values, each representing a subscript length within the array.
### First
Returns the first element of the array.
### IterateAll
Set if the iteration over an array only returns values that have been set(false) or if every element is returned(true) if set then the default value will be returned for each empty element.
### Max
The highest element addressable in a for i = 0 to n loop.
### MemoryPool
Returns the ShmVarStorage memory pool the array belongs to.
### SubMax
Returns an array of longs representing the max addressable element for each subscript in the array.
### Tag
Returns or sets the arrays Tag string up to 64 utf8 characters.
### Type
Returns the internal shmmem datatype cShmArray
### UseLock
Sets or clears the use of array locking for each access to an element. The values are always locked when being set or read. This locking refers to array functions/methods/properties.
### Value
Returns the same as count, the number of elements in the array.
### VirtAddress
Returns the virtual address of the array.

## Methods
### Clear
* clear()
Clears/frees the elements/values of an array
### Copy
* Copy(Optional tag As String = "") As ShmArray
Creates a deep copy of the array, the optional tag will set the tag for this array
tags are not copied by default.
### Export
*  Export() As String
Transforms the array into a text format that can be saved and loaded later
### Free
*  Free()
Frees the Array shared memory, releases all values and its lock
### FormatDim
* FormatDim(dims As Long[]) As String
Returns the dimensions as text, each padded to six digits, for example [000010,000020].
### FromCvs
*  fromCvs(value As String)
Reads the \n separated string blob, and loads the data into an exsisting single or 2d array
### FromImport - Static
* ShmArray.FromImport(TheMem As ShmMem, sourceFile As String) As ShmArray
Creates a new array in TheMem from a file made with Export, and returns it.
### GetCol
*  GetCol(SubscriptWanted As Integer, ...) As Variant[]
Returns the request column SubScript identifies the subscript index, it is followed by a subscript mask. the column indicated is returned using the mask as the location of the requested column.
```
   Dim mem As New Shmmem("myseg")                     ' using named memory, other apps can access Space
   With mem
     !a = New Shmarray(mem, [3, 3, 3], "This Array 1")
     !b = !a.GetCol(1,2,0,1) ' get col index 1, mask 2,0,1, the subscript 1 will iterate through [2,0,1],[2,1,1],[2,2,1]
   end with
```
### GetOffset
* GetOffset(Dims As Variant[], Optional SingleIndex As Long) As Pointer
Returns the real pointer to the memory location containing a virtual pointer to the actual value of an array element.
### GetRow
* GetRow(...) As Variant[]
Returns the row at the specified position. This always iterates through the last subscript in the array definition. The user passed the n-1 subscript identifying the row to be returned.
```
 Dim mem As New Shmmem("myseg")                     ' using named memory, other apps can access Space
   With mem
     !a = New Shmarray(mem, [3, 3, 3], "This Array 1")
     !b = !a.GetRow(2,0) ' will iterate through [2,0,0],[2,0,1],[2,0,2]
   end with
```
### Import
*  Import(data As String)
Reads the data that was created from a previous export and re creates the array from this information. Old data is deleted the array may be resized to fit the new data.
### LinearToSubScript
* LinearToSubScript(Position As Long) As Long[]
Converts the position of an element in the linear storage into its subscripts.
### List - Static
* ShmArray.List(VarStorage As Variant) As ShmArray[]
Returns all the arrays in the memory block.
### LocateByAddress
* locateByAddress(Virt As Pointer) As Pointer
Checks that Virt is the virtual address of an array in the shared memory: returns it when it is, Null when not.
### lock
* lock(Optional Wait_Time As Float = 30.0, Auto_Recovery As Boolean = False) As Boolean
Manually locks the array, when UseLock is set (without UseLock it returns True and does nothing). Returns True when it was locked.
* Wait_Time - how long to wait for a live process holding the lock, then an error is raised (it used to return False). A lock held by a process that ended is taken over.
* Auto_Recovery - ignored, kept for compatibility.
* The same process may lock more than once, each lock needs an unlock.
### ReDim
* ReDim(dims As Long[])
Redimensions the array, all data will be lost
### ToCvs
* ToCvs() As String[]
Returns comma separated text array, for 1d and 2d arrays.
### unlock
* unlock() As Boolean
Unlocks the array. Returns False when this process did not hold the lock, the call is then ignored




