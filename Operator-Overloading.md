# Operator Overloading
In Minima, operator-overloading is a fairly simple routine. Simply type the requested operator after the ```proc``` keyword instead of the usual procedure identifier. Minima will automatically make the binary/unary operator distinction simply by the argument count of the procedure. Every time an record of the same time is used in an expression, it's overloaded-operator procedure will be invoked.

## An Example
```
record complex {
  real
  imaginary

  proc init(real, imaginary) {
    set this.real to real
    set this.imaginary to imaginary
  }

  proc init(real) {
    goproc init as this(real, 0)
  }

  rem Purpose: Prints the value
  proc print {
    extern print(this.real, " + ", this.imaginary, "i")
  }

  rem Purpose: Overloads the negate operator
  proc - {
    return new complex(-this.real, -this.imaginary)
  }

  rem Purpose: OVerloads the add operator
  proc + (complex) {
    return new complex(this.real + complex.real, this.imaginary + complex.imaginary)
  }

  rem Purpose: Overloads the subtract operator
  proc - (complex) {
    if op_order {
      return new complex(this.real - complex.real, this.imaginary - complex.imaginary)
    }
    else {
      return new complex(complex.real - this.real, complex.imaginary - this.imaginary)
    }
  }

  rem Purpose: Overloads the multiply operator
  proc * (complex) {
    set real to this.real * complex.real + this.imaginary * complex.imaginary
    set imaginary to this.real * complex.imaginary + this.imaginary * complex.real
    return new complex(real, imaginary)
  }
}

set a to new complex(100, 2)
set b to new complex(2, 4)
set c to a * b
goproc print as c

```

Note that when you define an operator overload it will always be invoked without regard to whether the object came first, or came second. That's why it's important to always note the ```op_order``` flag when implementing an operator overload.

**Note:** Keep in mind ```op_order``` indicates whether the current object is the *first* operand or the *second* operand.