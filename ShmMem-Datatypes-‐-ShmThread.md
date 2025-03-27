# ShmThread
This Data type allows the creation and execution of linux threats from binary blobs stored in an executable shared memory segment.
Straight forward interface which allows creation and execution of threads withing the gambas executable. This is meant for creating in memory JIT'S or very fast synchronous or asynchronous functions that operate on gambas variables. Implemented in assembly or C languages. C being the most portable from arm to x86-64.
The binaries that are executed must be linked as Position independent executables. The templates included Build scripts included in this project help to achieve this goal.

# Interface
## Creating New Thread
```
Public Sub _new(SysMem As ShmMem, Ident As Variant)
```
* SysMem      - the shared memory block to use for this thread
* Ident       - There are 2 types of idents that can be provided Virtual Pointer or Shared Mem Symbol name
* * Virtual Pointer        - this is the offset from the start of the shared memory segment to begin execution
* * Shared Mem symbol name - this is a string containing the name of a symbol in the shared memory segment
* * * This is the most commonly used interface

Threads may be created and referenced in two ways:
* Creating a new thread
```
  dim smem as ShmMem
  smem = New ShmMem(1280000, "test", 3000, 2.1, True)
  with smem
     !a = File.Load("templates/pthreadPassString.bin")
     dim aThread as new shmThread(smem,"a")            ' pass the shared mem and the 
                                                       '   name of the symbol storing the blob
     aThread.execute("This Message")                   ' start the background thread and wait 
                                                       '   for it to complete
     ' or start the thread and don't wait for completion
     aThread.execute("That message",false)
     ' do something else
     aThread.WaitComplete()
  end with 
```
* Threads can also be created from any memory allocated from the executable memory segment.
```
  dim smem as ShmMem
  smem = New ShmMem(1280000, "test", 3000, 2.1, True)
  with smem
     dim sBlob as string = File.Load("templates/pthreadPassString.bin")
     !a = sBlob                                        ' Copy the content of the sBlob into shared mem segment
     ' or 
     !a = .alloc(1000)
     ' write some byte to the memory and then .... byte@(!a+1) = 0x60 
     dim aThread as new shmThread(smem,"a")            ' pass the shared mem and the name of the symbol storing the blob
     'Alternately dim aThread as new shmThread(smem,!a)' Pass the virtual address of the memory to call
     aThread.execute("This Message")                   ' start the background thread and wait for it to complete
     ' or start the thread and don't wait for completion
     aThread.execute("That message",false)
     ' do something else
     aThread.WaitComplete()
  end with 
```
* Or You may allocate a byte array and use it later for JIT creation and execution
```
  dim smem as ShmMem
  smem = New ShmMem(1280000, "test", 3000, 2.1, True)
  with smem
     !a = .alloc(1000)
     dim aThread as new shmThread(smem,"a")            ' pass the shared mem and the name of the symbol storing the blob
     sThread[0] = &H22                                 ' write bytes directly to the memory for jit usage 
     aThread.execute("This Message")                   ' start the background thread and wait for it to complete
     ' or start the thread and don't wait for completion
     aThread.execute("That message",false)
     ' do something else
     aThread.WaitComplete()
  end with 
```
 
