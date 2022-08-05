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

struct String
{
    unsigned int length;
    // A c-string.
    char * value;
}
```

# Reference

## Symbol
```
Symbol :type = type string name
```

```C
struct Symbol
{
    String name;
}
```

## BinOp
```
type -> type
BinOp T = type (T T) (lhs rhs)
```

```C
struct BinOp
{
    Variant lhs, rhs;
};
```

## UnOp
```
type -> type
UnOp T = type (T) (rhs)
```

```C
struct UnOp
{
    Variant rhs;
};
