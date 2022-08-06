# Primitive Types

* Integers
* * i64, i32, i16, i8 for signed intgers with xy bits in ixy.
* * u64, u32, u16, u8 for unsigned intgers with xy bits in uxy.
* * int for multi-precision integer (whole number).
* * * gmp is a good multi-precision library.

* Floating Point Numbers
* * f64, f32, f16 for xy bit floating point numbers in fxy

* Booleans
* * bool with the values true and false like in C.

# Declarations of Types of Variables can be inlined.

```
x :int = 3
# Above is preferred over:
nil -> int
x = 3
```

# Tuples

Even single variables are tuples: tuples of size 1, that only have one element. In this case, the parenthesis can be left out: `(a)` = `a`. This holds true especially for function type declarations.
The empty tuple is special it can be written as `()` or `nil`. `(nil)` is not the same as `nil`. A use of this may at some point be discovered.

# The Type Constructor

The function `type` creates a new type:
```
# The first tuple defines the type structur. The second tuple defines names for access.
rational :type = type (int int) (top bottom)
x :rational = (12 13)
y :int = x.top
# Normal indexing works too.
z :int = x.1
```

# Simple types or "Plain old Data" (PoD)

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

# Complex Data Types requiring Indiretion

Indirection is typically realized with pointers (in C).

## Recursive Type: Linked list

Types can be 'or'd' with `|` like in EBNF.
```
Linked'List :type = type ((flt Linked'List) | (flt nil)) (value next)

# Funny how the type of Linked'List perfectly descripes the types of the arguments needed to construct a Linked'List!
# If this is hard to understand, examples of using this constructor can be added.
Linked'List -> Linked'List
Linked'List value next = return (value next)
```