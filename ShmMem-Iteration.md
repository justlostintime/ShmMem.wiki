# Iteration implementation
It is possible to iterate through the shared memory. Iteration progresses through a sorted list of Symbol names. Each iterations returns the variant value of the symbol and the key property is set to the name of the symbol.
## Example:
```
dim mymem as new shmmem  ' use the defaults for unnamed memory
with mymem
   !a = 100
   !b = "this"
   for each v as variant in mymem
     print mymem.key;"=";v
   next
end with
```
## Outputs:
```
#onnew=Holding Queue for new symbol creation
a=100
b=this
```


