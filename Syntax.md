# Minima's Syntax

### Variable assignment
```
set myvar to anothervar
set myvar to 100
```

### Getting a reference
```
set myvar to ref anothervar
```

### Array-Index assignment
```
set myvar[index] to anothervar
set myvar[1] to 100
```

### Procedure Calls
```
goproc myprocedure(arg1, arg2, 100)
goproc procedurewithnoarguments
```
Note: All arguments, by default, are passed in by reference in a procedure call.

### Calling Built-In Procedures
```
extern print("Hello there")
```
Note: For further reading, go to [this wiki page](https://github.com/TheRealMichaelWang/minima/wiki/Built-Ins) fore a list of built-in-procedures, and more information regarding built-in-procedures.

### Function definition
```
proc myfunc(arg) {
    return arg
}

proc recurse {
    goproc recurse
}
```

### Dynamic Array Allocation
```
set myarray to alloc[mysize]
set myarray to alloc[100]
```

### String literals
```
set mymsg to "Well, hello there!"
```

### Including external code
```
include "myothersrc.txt"
```