# ShmMem project
ShmMem is a shared memory library allowing the user to utilize Linux's Shared memory feature. 

Implemented in this library is the useful constructs of Arrays, Lists, Fifo/Filo, Queues, prioritized queue's.
The framework for the creation of custom Shared data types are also provided by this library.

Hopefully the user will find this Gambas3 library useful and the interface intuitive and simple to implement within projects.

This library is tested with with Gambas3 3.18 thru the current release.

# Implementation
The Shared memory library is implemented as a number of independent classes which may be used for many different purposes. Each class provides independent interfaces to manage blocks of memory at various levels. In some applications it may be faster to reference values at a lower level than provided by the high level user interface. 

## ShmMem class
This is the highest level user interface class. This instantiates each of the other classes and provided a unified user interface to the functionality.

## ShmMemBlock Class
This class actually creates the named  or unnamed memory segments. It implements the lowest level interface to the physical memory segments created. It implements the lock used to access the memory.

## ShmLock module
The robust, process shared, recursive mutexes used by the memory block, lists, queues and arrays. A lock held by a
process that dies is taken over by the next one, instead of waiting for ever.

## ShmManage class
This class implements the virtual memory address scheme and manages the allocations at the lowest level, Servicing the higher levels calls to allocated and freed memory blocks. It manages the free list and the allocated list. Responsible to maintain as much as possible unfragmented memory blocks.

## ShmVarStorage class
This implements the concept of variable values. It manages the storage and retrieval of values_types from the Managed memory. It manages and knows about the way different types of values are stored and retrieved. I manages the Custom Data Types used by the Shared memory environment.

## ShmSymbolTable Class
This Allows the user to manage variable values through a shared symbol table. It uses the Var Storage interface to store and retrieve value associated with Symbol names. This is implemented as a hash table with buckets.





