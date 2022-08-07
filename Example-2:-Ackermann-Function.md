See https://de.wikipedia.org/wiki/Ackermannfunktion.
This example shows argument decomposition. This is the Haskell example from wikipedia:
```
ack 0 m = m+1
ack n 0 = ack (n-1) 1
ack n m = ack (n-1) (ack n (m-1))
```
If this feature got implemented into fun, this is how it looked like:
```
(int int) -> int
ack 0 m = m+1
ack n 0 = ack (n-1) 1
ack n m = ack (n-1) (ack n (m-1))
```
I think this looks really cool. The other version would be:
```
(int int) -> int
ack n m =
    if n = 0:
        return m + 1
    else if m == 0:
        return ack(n - 1, 1)
    else:
        return ack(n - 1, ack(n, m - 1)) 
```