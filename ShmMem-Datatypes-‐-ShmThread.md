# ShmThread
This Data type allows the creation and execution of linux threats from binary blobs stored in an executable shared memory segment.
Straight forward interface which allows creation and execution of threads withing the gambas executable. This is meant for creating in memory JIT'S or very fast synchronous or asynchronous functions that operate on gambas variables. Implemented in assembly or C languages. C being the most portable from arm to x86-64.
The binaries that are executed must be linked as Position independent executables. The templates included Build scripts included in this project help to achieve this goal.

See [Executable Blocks](https://github.com/justlostintime/ShmMem/wiki/Executable-Blocks) for making an executable segment, the rules a blob must follow, passing data, and the assembler and C templates with their build scripts.

# Interface
## Creating New Thread
```
Public Sub _new(SysMem As ShmMem, Ident As Variant, Optional ProgramLength As Integer = 0)
```
* SysMem      - the shared memory block to use for this thread
* Ident       - There are 2 types of idents that can be provided Virtual Pointer or Shared Mem Symbol name
* * Virtual Pointer        - this is the offset from the start of the shared memory segment to begin execution
* * Shared Mem symbol name - this is a string containing the name of a symbol in the shared memory segment
* * * This is the most commonly used interface
* ProgramLength - with Ident = "", allocates ProgramLength bytes in SysMem for the program (the Auto property is then True)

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
 

## Properties
All are read only.
### Auto
True when the program memory was allocated by the constructor (Ident = "" and a ProgramLength).
### Attribute
The pthread attributes of the thread.
### Call_Args
The argument pointer passed to the thread.
### Call_Memory
The ShmMem the thread runs in.
### Function_Address
The real address of the function the thread runs.
### Function_VirtAddr
The virtual address of the function in the shared memory.
### Result
The value returned by the thread.
### Thread
The pthread handle of the thread.

## Methods
### Cancel
* Cancel() As Integer
Asks the thread to stop (pthread_cancel). Returns 0 when the request was sent.
### Execute
* Execute(Optional arg As Pointer = Null, WaitToComplete As Boolean = True) As Variant
Starts the thread with arg, and waits for it to complete unless WaitToComplete is False.
### Kill
* Kill(Optional signumber As Integer = Signal.SIGKILL) As Integer
Sends a signal to the running thread, SIGKILL by default.
### WaitComplete
* WaitComplete() As Variant
Waits for the running thread to complete and returns its result (the pthread_join error code if the join fails). This should be used most of the time, a thread left running in the background can be dangerous.

