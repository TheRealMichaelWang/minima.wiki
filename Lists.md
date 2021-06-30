# STL ```list.min```
The code found in this file implements a generic, dynamically sized collection as a doubly-linked list. 

## Usage
Type ```include "list.min"``` to include this library. If that isn't working, please make sure that:
* The *unzipped* contents of ```stl.zip``` are placed in the *working directory* of ```minima.exe```.
* Your version of minima is up to date. 

## An Example
```
include "list.min"

set list to new list

set i to 100
while dec i {
  goproc push_back as list(i)
}

while list.size {
  extern printl(goproc pop_front as list)
}
```

## List
This is an abstract record that implements a doubly-linked list.

### Properties
**Note: It is recommended that you do NOT change any of these properties - only read them.**
| Identfier | Type | Purpose
| --- | --- | --- |
| Size | Numerical | Represents the amount of elements in the list. 
| Head | Node | Represents the head node of the list.
| Tail | Node | Represents the tail node of the lsit.

### Initializers
| Usage | Expected Arguments | Functionality |
| --- | --- | --- |
| ```new list``` | 0 | Initializes an empty list. This is the default initializer for `list`. |
| ```new list(array)``` | 1 | Initializes an empty list, then adds the contents of the array into the list. |

### Procedures
| Identifier | Expected Arguments | Functionality |
| --- | --- | --- |
| ```front``` | | Returns a reference to the first element in the list. If the list is empty, return null. |
| ```back``` | | Returns a reference to the last element in the list. If the list is empty, return null. |
| ```push_front``` | value | Inserts a value to the beginning of the list. |
| ```push_back``` | value | Inserts a value to the end of the list. |
| ```pop_front``` | 0 | Returns the front of the list, and removes it. If the list is empty, return null |
| ```pop_back``` | 0 | Returns the back of the list, and removes it. If the list is empty, return null |
| ```array``` | 0 | Returns an array representation of the list. Note that the returned array is a "shallow copy" |