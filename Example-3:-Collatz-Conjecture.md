A version using multi-precision integers:
```
int -> bool
# This is a documentation comment.
# Tests if the Collatz sequence reaches m when starting from n.
Collatz'reaches n m =
    int n' = n
    int iteration'count = 0
    int cycle'length'to'test = 2
    int cycle'test'number = m
    while n' != m and n' != cycle'test'number:
        if (even n'):
            n' = n' / 2
        else:
            n' = (3 * n' + 1) / 2
        counter += 1
        if counter == cycle'length'to'test:
            # This test for cycles is more an idea than a working implementation, so it might be wrong.
            cycle'length'to'test = counter * 2 + 2
        cycle'test'number = n'
    
```