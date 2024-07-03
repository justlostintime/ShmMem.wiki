# ShmList
This implements lists that may be shared between tasks and applications. This class is inherited by all other list/queue classes.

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
       Dim MyList as new ShmList(mymem,"this list") ' use mymem for storage, virt address = 0 new list, global yes, tag
       !a = new ShmList(mymem,"this list")          ' use mymem for storage, virt address = 0 new list, global yes, tag
    end with
```

