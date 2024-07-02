# Defining a Shared Symbol
Symbols are created dynamically as they are referenced and the value type is defined by the type of data being referenced by them.
The symbols are referenced/created using the class variable access method.<br>
If a variable does not exist during an value assignment it is created and the value is saved.<br>
If referenced to retrieve a value an error will be created if it is not found.<br>

Symbols are basically a property of the shared memory object.

## Example ways to define
```
public mymem = new ShmMem  ' Creates an un-named memory segment
with mymem
   !a = "this message"     ' the ! is a way that gambas uses to access a property of the object
   .a = 1                  ' the . is synonymous with the !
   mymem["a"] = 200.0      ' As an element of the shared memory object.
end with
```
All of the above methods are exactly equivalent.
