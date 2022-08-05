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
};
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
};
```

## String
```
String: type = type string value
```

```C
struct String
{
    unsigned int length;
    // A c-string.
    char * value;
};
```

## Integer
Note that this is more of a string as a real number. It can be converted and assigned to various number-types.
```
Integer :type = type string value
```

```C
struct Integer
{
    String value;
};
```

## Float
Note that this is more of a string as a real number. It can be converted and assigned to various number-types.
```
Float :type = type string value
```

```C
struct Float
{
    String value;
};
```

## List
```
type -> type
List: type = type string value
```

```C
struct List
{
    unsigned int size;

    Variant * ptr;
};
```

## Tuple
```
type -> type
List: type = type string value
```

```C
struct List
{
    unsigned int size, capacity;
    Variant * ptr;
};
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
