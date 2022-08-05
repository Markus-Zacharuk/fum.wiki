# Overview
This document is right now the result of throwing the rules of fun together. A more structured version of this may result later on.
## Strengths
Mathematical stringency combined with the ease of having mutability in one level (that of a function body).
## Limitations
Handling very mutable state machine models. Building an asynchronous server might be hard to implement as of now like other examples. Though it using a database application and talking to it in fun might change things. Even better if that database would be written in fun and offered an interface fitting to fun's style.
# Principles
## Intensionality versus Extensionality
Yeah let's handle this subject that mathematitians and philosophers, but especially mathematitians like so much.
# Functions
## Calling syntax
A function get's called lambda-ish:
```python
# 'add' is the function that get's called with arguments '2' and '3'
x = add 2 3
# Nest function calls by grouping with parenthesis
x = add 1 (add 2 3)
x = add (add (add 1 2) (add 3 4))
# Carefull! Here sub is the first argument to add! 3 is the third argument.
x = sub add 2 3
```

## Everything is a Function.
Well, in fun not literally everything is a function, but it's more on the function-everything-y side.
* A variable is a function wich takes zero arguments, but returns a value.
* There is no special syntax to declare a type. Instead types get created by a call to the built-in function 'type'.
* * A type (like a user defined struct/class in C++) is a function that returns a type.
* * A templated type (to use C++-lang here) is a function that takes at least one argument and returns a type.
* Other things too can be seen as functions, but they make no difference in understanding fun.

## Function Calls
```python
(int int) -> int
f x y =
    return x + y
```
```python
int -> int
faculty n =
    if n < 1:
        return 0
    result :int = 0
    for i :int in 1 .. n:
        result += i
    return result
```
## Macros and the type `ast`
Macros are functions that accept the type `ast`. A function may have `ast` for one or more arguments and any other types for other arguments. As fun get's more mature, it's ast and how to handle it get's more specified.
A very simple way to handle the ast is to put the `ast` argument into normal code:
```
ast -> ast
macro'example ast'argument =
    # 
    ast'argument ast'argument))
x : int = macro'example (+ 1 2
# get's evaluated to    (+ 1 2 (+ 1 2))
```
Procedural code can be implemented using macros. This is as of now discouraged.
# Type System
## Declarations of Types of Variables can be inlined.
```python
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
```python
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