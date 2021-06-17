# Built-Ins
At present, Minima supports a couple of IO-related built-in-procedures. In the future, more will be added.

### Syntax
To call a built-in procedure, type
```
extern procedurename(procedure, args)
extern procedurewithnoargs
```
Built in procedures take in a dynamic-amount of arguments. That means that there is no expected argument length.

### Print (```print```)
Calling the procedure ```print``` provides a console-representation of each argument passed in. No arguments are expected, and any passed in will be ignored.

### Print Line (```printl```)
Calling the procedure ```printl``` calls the procedure ```print``` and outputs a ```\n``` immediately thereafter.

### Input (```input```)
Calling the procedure ```input``` procedure prompts the user for input, then returns it's value. No arguments are needed, however passing in the argument ```'n'``` (a primitive character 'n' which stands for numerical) will tell the procedure to parse the input as a numerical, and return it.

### Get Length (of an collection/array, ```len```)
Calling the procedure ```len``` procedure returns the length of an array. Note that this procedure expects one argument of type collection.

### Random (```random```)
Generates a random number between 0 and 1. All arguments are ignored. Include ```random.min```, which can be found in Minima's STL, to extend the functionality of random.