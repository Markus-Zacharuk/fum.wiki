```
Vector'2d : type = type (f64 f64) (x y)

(Vector'2d Vector2'd) -> Vector'2d
+ a b = return Vector'2d (a.x + b.x) (a.y + b.y)
- a b = return Vector'2d (a.x - b.x) (a.y - b.y)
* a b = return Vector'2d (a.x * b.x) (a.y * b.y)

(Vector'2d Vector2'd) -> f64
** a b = return (a.x * b.y) - (b.x * a.y)
```