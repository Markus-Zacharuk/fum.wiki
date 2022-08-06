## Calling syntax
A function get's called lambda-ish:
```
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
```
(int int) -> int
f x y =
    return x + y
```

```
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

# Evaluation Convention
A function call evaluates the arguments from left to right before it evaluates it's body and after that returns the resulting value. Compilers can differ from this (e.g. for optimization) if the function call results to the same output.