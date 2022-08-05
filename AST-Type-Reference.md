# Introduction
I am using C++ templates to describe the templated types. A Compiler can instantiate these templates to C-Structs. Maybe use macro-templates?

# C Implementation

```C
enum Type
{
    BinOp,
    UnOp,
};

struct Variant
{
    enum Type;
    void * value;
};
```

# Reference

## BinOp
```
Bin'Op'Value'Type : type = type 
type -> type
BinOp T = type (T T) (lhs rhs)
```
```C
template <class T>
struct BinOp
{
    T lhs, rhs;
};
```

## UnOp
```
type -> type
UnOp T = type (T) (rhs)
```