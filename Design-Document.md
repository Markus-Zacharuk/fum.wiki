# Type System
## Declarations of Types of Variables can be inlined.
```
x :int = 3
# Above is preferred over:
nil -> int
x = 3
```
## Tuples
Even single variables are tuples: tuples of size 1, that only have one element. In this case, the parenthesis can be left out: `(a)` = `a`. This holds true especially for function type declarations.
The empty tuple is special it can be written as `()` or `nil`. `(nil)` is not the same as `nil`. A use of this may at some point be discovered.
## The Type Constructor
The function `type` creates a new type:
```
# The first tuple defines the type structur. The second tuple defines names for access.
rational :type = type (int int) (top bottom)
x :rational = (12 13)
y :int = x.top
# Normal indexing works too.
z :int = x.1
```
## Simple types or "Plain old Data" (PoD)
PoDs are like PoDs in C (Structs).
```
() -> type
Coordinate'2d = return type (flt flt) (x y)

(flt flt) -> Coordinate'2d
Coordinate'2d x y = return (x y)
# This type signature should work too:
# ((flt flt) (flt flt)) -> (flt flt)
(Coordinate'2d Coordinate'2d) -> Coordinate'2d
+ a b =
    return Coordinate'2d (a.x + a.x) (a.y + b.y)
    # Other way to construct Coordinate2d:
    return ((a.x + a.x) (a.y + b.y)) # Compiler should warn if code is not reacheable like here.
```
## Complex Data Types requiring Indiretion
Indirection is typically realized with pointers (in C).
### Recursive Type: Linked list
Types can be 'or'd' with `|` like in EBNF.
```
Linked'List :type = type ((flt Linked'List) | (flt nil)) (value next)

# Funny how the type of Linked'List perfectly descripes the types of the arguments needed to construct a Linked'List!
# If this is hard to understand, examples of using this constructor can be added.
Linked'List -> Linked'List
Linked'List value next = return (value next)
```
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