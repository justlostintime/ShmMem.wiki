# ShmStorableClass
A base class for your own Gambas classes whose objects are stored in shared memory, saved in images and shared between tasks and applications.

Inherit it and the object is written and read for you: every public variable and property of your class is stored. Without it a class must define its own `_read` and `_write` methods (see Writing your own _read and _write below).

```
' Gambas class file: Person.class
Inherits ShmStorableClass

Public Name As String
Public Age As Integer
Public Phones As String[]
```
```
Dim mymem As New ShmMem("mymem")
Dim p As New Person

p.Name = "jane"
p.Age = 40
mymem!person = p                    ' a copy of the object is stored in shared memory

' in another task or application using "mymem"
Dim q As Person = mymem!person      ' a new Person object with the stored values
Print q.Name, q.Age
```
The value read back is a new object, a copy: changing it does not change the stored value. Assign it again to store the change.

# What is stored
* The class version (an Integer), then the value of each public variable and property of the object, in the order Gambas lists the class symbols.
* Values are written with `Write As Variant`, so any type that can be written that way can be stored: native values, arrays, collections and other storable objects.
* Methods, constants and static variables are not stored.
* The Tag property is stored too.

# Rules for your class
* Every public property must be writable: reading the object sets each property again. A read only property makes the read fail with "'Class.Property' is read only".
* The class must be available, with the same name, in every program that reads the object.
* Adding, removing or reordering public variables changes the stored layout: objects saved before the change can not be read correctly after it.

# Interface
## Creating
* New YourClass(Optional LoadFrom As Variant = Null)
* LoadFrom - Null creates a normal new object.
* * a Pointer - reads the object from the memory at that address.
* * a File - reads the object from the file.
* Any other value raises "Invalid object type specified for loading/copy". See Limitations.

## Properties
### Tag
* Tag As String
* Read or write. Defaults to the name of the class.

## Methods
### CheckVersion
* CheckVersion(VersionNumber As String) As Integer
* Returns the version of the object minus VersionNumber: 0 when they are the same.
### GetObjectVersion
* GetObjectVersion() As Integer
* Returns the version of the object.
### ToString
* ToString() As String
* Returns a printable list of the stored values: name, Gambas type and value. Objects are shown as their address.

## Special methods
These are called by Gambas and the library. Override them in your class only to change how the object is stored.
* _write(mFile As File) - writes the version and the values.
* _read(mFile As File) - reads the version and the values.
* _serialize() As Integer - the number of bytes _write writes.
* _compare(OtherObject) As Integer - compares the values one by one: 0 when equal, 1 or -1 at the first difference. Raises "Object versions not equal or not found" when the versions differ.

# Writing your own _read and _write
A class that does not inherit ShmStorableClass can be stored when it defines both methods. Read the values in the order they were written.
```
' Gambas class file
Public Name As String
Public Count As Integer

Public Sub _write(hFile As Stream)
    Write #hFile, Name As String
    Write #hFile, Count As Integer
End

Public Sub _read(hFile As Stream)
    Name = Read #hFile As String
    Count = Read #hFile As Integer
End
```
See SharedObjectExample.class in the library source for a longer example.

# Limitations
These are how the class behaves now:
* The version is always 1 (ShmStorableClass.classversion). A `classversion` constant declared in your class is not used, so the version can not be used to tell apart the layouts of your class.
* There is no way to convert objects stored with an older layout: the conversion hook (_convertStream) is private and does nothing.
* Creating an object from another object, New YourClass(OtherObject), always raises "Invalid object type specified for loading/copy".
