# Minima's Syntax

### Variable assignment
```
set myvar to anothervar
set myvar to 100
```

### Array-Index assignment
```
set myvar[index] to anothervar
set myvar[1] to 100
```

### Function calls
```
goproc myprocedure(arg1, arg2, 100)
goproc procedurewithnoarguments
```

### Calling Built-In Functions
```
extern print("Hello there")
```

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