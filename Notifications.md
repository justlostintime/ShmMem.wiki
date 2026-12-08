# Introduction
These functions only work with values that are assigned to a symbol table entry.

ShmMem has four types of notifications available to users.
1. Notify when a Symbol is created
1. Notify when a symbol is removed/deleted
1. Notify when a Specific symbol changes value
1. Notify when any symbol changes value

Each notification does as the names suggest. The App/Task receives an event with the following parameters
1. The name of the variable
1. The value of the variable - new and changed only
1. Indication if the request timed out, this was an option when asking for changes.

# How the notifications are delivered
* Each process that asks for notifications has its own queue in the shared memory and a notify pipe, /dev/shm/shmmem-notify-&lt;pid&gt;.
* There is one pipe per process: every segment and namespace of the process waits on it, and each delivers what is on its own queue.
* A change is put on the queue of every process waiting for it, then a byte is written to that process's pipe.
* The pipe is watched by the Gambas event loop: the event is raised as soon as the program returns to the event loop (for example in a Wait).
* A program that is busy and does not return to the event loop gets its waiting events when it next creates, writes or removes a variable.
* No signals are used.
* A pipe left by a process that ended without closing it is removed by the next process that opens its pipe.
* The queue is in the list of waiting processes of every variable the process watches. Closing the segment (Shm.End, or freeing the ShmMem object) takes it out of each of those lists, then frees it.
* A process that ended without closing the segment, or crashed, is found at the next write of a variable it watched: its queue is taken out of every list, then freed.
* Before 2.4.2 the queue of an ended process could be freed while other variables still pointed at it: every write of those variables then raised "List/Queue - the list was freed". A segment that was closed and opened again in the same process also left a queue that grew without being read. Update to 2.4.2 or later.

# Using the notifications

## On creation of a Symbol
Have a look at the [Shmmem - NotifyOnNew](https://github.com/justlostintime/ShmMem/wiki/Interface#notify-on-new-symbol) for details
```
Public sub main()
   Dim myshm as new shmMem
   myshm.NotifyOnNew(true, me, "WhenChanged")
   myshm!newvar=100
   wait 3               ' let it print
   quit 0
end
Public sub WhenChanged(Varname as string, Value as variant, timed_out as boolean)
' do something , the value is set to the first value, the timed out is always false
end
```
## On Removal/Deletion of a Symbol
Have a look at the [Shmmem - NotifyOnRemove](https://github.com/justlostintime/ShmMem/wiki/Interface#notify-on-remove-symbol) for details
```
Public sub main()
   Dim myshm as new shmMem
   myshm.NotifyOnRemove(true, me, "WhenRemoved")
   myshm!newvar=100
   MyShm.remove("newvar")
   wait 3               ' let it print
   quit 0
end

Public sub WhenRemoved(Varname as string, Value as variant, timed_out as boolean)
' do something, The value and timed out are set to false, false always
end
```

## On Specific Symbol Value changed
Have a look at the [Shmmem - Notify](https://github.com/justlostintime/ShmMem/wiki/Interface#notify-on-change) for details
```
Public sub main()
   Dim myshm as new shmMem
   myshm!newvar=100
   myshm.Notify("newvar", me, "WhenChanged",20,"This tag")
   myshm!newvar=200
   MyShm.NotifyStop("newvar", me, "WhenChanged","This tag")   'symbol, object, method and tag must match the notify request
   wait 3               ' let it print
   quit 0
end

Public sub WhenChanged(Varname as string, Value as variant, timed_out as boolean)
' do something
end
```
## On Any Symbol Value changed
Have a look at the [Shmmem - Notify](https://github.com/justlostintime/ShmMem/wiki/Interface#notify-on-change) for details
```
Public sub main()
   Dim myshm as new shmMem
   myshm!newvar=100
   myshm.NotifyOnAny(true, me, "WhenChanged")
   myshm!newvar=200
   MyShm.NotifyOnAny(false, me, "WhenChanged")   'this must match exactly the notify request
   wait 3               ' let it print
   quit 0
end

Public sub WhenChanged(Varname as string, Value as variant, timed_out as boolean)
' do something
end
```



