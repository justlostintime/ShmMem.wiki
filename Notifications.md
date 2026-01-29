# Introduction
These functions only work with values that are assigned to a symbol table entry.

ShmMem has three types of notifications available to users.
1. Notify when a Symbol is created
1. Notify when a symbol is removed/deleted
1. Notify when a Specific symbol changes value
1. Notify when any symbol changes value

Each notification does as the names suggest. The App/Task receives an event with the following parameters
1. The name of the variable
1. The value of the variable - new and changed only
1. Indication if the request timed out, this was an option when asking for changes.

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
   MyShm.NotifyStop("newvar", me, "WhenChanged",20,"This tag")   'this must match exactly the notify request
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



