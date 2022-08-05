# Optimizations
## Mutate State by inlining Functions
In C you can pass a pointer of type T to a function, and this function can then mutate the state of the pointed to (referenced) value.
Let's look at an example:
``` C
void double_the_number(int * number) 
{ 
    *number += *number;
    return; 
}
```
Now in fun:
```haskell
int -> int
double'the'number number = return number * 2

() -> ()
some'function =
    number :int = 23
    # Let's double our number:
    number = double'the'number number
```
The reference to the variable that is assigned the result of a function call can be passed as reference a version of the compiled function. So the example can be compiled to this C code:
```C
// This is the standard version that can be called in case the optimization is not possible.
int double_the_number(int number) 
{ 
    return number * 2; 
}
// Maybe mark it as inline for the compiler? Even go crazy and make a macro?
void double_the_number(int * number) 
{ 
    *number = *number * 2;
    return; 
}
void some_function()
{
    int number = 23;
    double_the_number(&number);
}
```
A point to add: This should in theory work even if a reference get's passed from function to function (deep into the stack trace). Function arguments are immutable.
## Writing C in fun
As of now, the general idea is to compile fun to C and then compile this C Code. There are things just better written in C. putting it into the compiled C code should be easy. Checking it while compiling fun is otherwise hard. Upside is that it's not C++!