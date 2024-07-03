# ShmArray
This implements Static Arrays that may be shared between tasks and applications. Arrays may have up to 10 dimensions.
the size of an array is limited by the amount of memory created when the shared memory block is created.

# Interface
## Creating a new Array
```
Public Sub _new(VarStorage As Variant, Optional SubscriptsOrVirtAddressOrTag As Variant,
                Tag As String = "")
* VarStorage        - the memory block you wish to create the array in.
* Subscript | Tag | Virtual address
* * Subscript       - an array of dimensions each being a long value **[10,10,10]** up to 10 dimensions.
* * Tag             - the tag assigned when the array was originally created. Returns a reference object to that array.
* * Virtual Address - The virtual address of the array in memory. Returns a reference object to the array.
* Tag               - A tag added to the array when originally created.

```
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
        Dim cc As Shmarray = !a.Copy("A good Copy")
        For ia = 0 To !a.submax[0]
            For ib = 0 To !a.submax[1]
                For ic = 0 To !a.submax[2]
                    Print "By Element address["; ia;; ib;; ic; "]";; !a[ia, ib, ic];; cc[ia, ib, ic]
                Next
            Next
        Next
```
## Properties
### Address
Returns the virtual address of the Data Portion of the array
### Count
Returns the total number of elements in the array
### Default
Returns or sets the default value for entries not yet set to a value.
The array will not use memory to store the default value, it will be returned when ever an empty array element is refrenced.
### Dimensions
Returns a long array of values, each representing a subscript length within the array.
### IterateAll
Set if the iteration over an array only returns values that have been set(false) or if every element is returned(true) if set then the default value will be returned for each empty element.
### Max
The highest element addressable in a for i = 0 to n loop.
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
Return the virtual address of the array.




