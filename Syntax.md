# Minima's Syntax

### Comments/Remarks
```
rem this is a comment
```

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

goproc subproc as object(arg1) rem this is a sub-proc call
```
Note: All arguments, by default, are passed in by reference in a procedure call. For more information regarding record sub-procedures, refer to [this wiki page](https://github.com/TheRealMichaelWang/minima/wiki/Records).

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

### Define a Record
```
record person {
  name
  age
  proc init(name, age) {
    this.name = name
    this.age = age
  }
}
```
Seriously, go read [this page](https://github.com/TheRealMichaelWang/minima/wiki/Records) for more need-to-know stuff on records.

### Including external code
```
include "myothersrc.txt"
```