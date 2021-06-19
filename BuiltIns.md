# Built-Ins
At present, Minima supports a couple of IO-related built-in-procedures. In the future, more will be added.

### Syntax
To call a built-in procedure, type
```
extern procedurename(arg1, arg2, arg3)
extern myproc(arg1)
extern procedurewithnoargs
```
Built in procedures take in a dynamic-amount of arguments. That means that there is no expected argument length.

### Print (```print```)
Calling the procedure ```print``` provides a console-representation of each argument passed in. No arguments are expected, and any passed in will be ignored.

**Example:**
```
extern print("Hello there")
```

### Print Line (```printl```)
Calling the procedure ```printl``` calls the procedure ```print``` and outputs a ```\n``` immediately thereafter.

**Example:**
```
extern printl
extern printl("General Kenobi!")
```

### Input (```input```)
Calling the procedure ```input``` procedure prompts the user for input, then returns it's value. No arguments are needed, however passing in the argument ```'n'``` (a primitive character 'n' which stands for numerical) will tell the procedure to parse the input as a numerical, and return it.

**Example:**
```
set mystr to extern input
set number to extern input('n')   rem 'n' flag forces "input" to try and parse and return the input as a numerical
```

### Get Length (of an collection/array, ```len```)
Calling the procedure ```len``` procedure returns the length of an array. Note that this procedure expects one argument of type collection.

**Example:**
```
set array to alloc[500] 
extern print(extern len(array))   rem will print "500"
```

### Random (```random```)
Generates a random number between 0 and 1. All arguments are ignored. Include ```random.min```, which can be found in Minima's STL, to extend the functionality of random.
```
set rand_num to extern random   rem returns a random from 0 to 1
```