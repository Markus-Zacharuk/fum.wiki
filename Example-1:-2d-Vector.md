```
Vector'2d : type = type (f64 f64) (x y)

(Vector'2d Vector2'd) -> Vector'2d
+ a b = Vector'2d (a.x + b.x) (a.y + b.y)
- a b = Vector'2d (a.x - b.x) (a.y - b.y)
* a b = Vector'2d (a.x * b.x) (a.y * b.y)


(Vector'2d f64) -> Vector'2d
* a s = Vector'2d (a.x * s) (a.y * s)
/ a s = Vector'2d (a.x / s) (a.y / s)

(Vector'2d Vector2'd) -> f64
`x` a b = ((a.x * b.y) - (b.x * a.y))
distance a b = |a - b|

Vector'2d -> f64
|| a = sqrt ((a.x ** 2) + (a.y ** 2))

Vector'2d -> Vector'2d
normalize a =
    f64 length = |a|
    return Vector'2d (a.x / length) (a.y / length)

Particle :type = type (Vector'2d Vector'2d f64 f64) (position velocity mass radius)

([Particle] f64) -> [Particle]
move'particles particles delta'time =
    # Let's signal to the compiler, that it may mutate 'particles' instead of the result. 
    # It still needs to check if it doesn't change the the programs semantic.
    result :[Particle] = particles
    for particle in result:
        particle.position += particle.velocity * delta'time
    return result

(Particle Particle) -> (Particle Particle)
collide'particles a b =
    if distance b.poistion a.position > a.radius + b.radius:
        return (a b)

    Vector'2d unit'normal = normalize (a.position - b.position)
    Vector'2d unit'tangent = Vector'2d -unit'normal.y unit'normal.x
    
    f64 an = unit'normal `x` a.velocity
    f64 at = unit'tangent `x` a.velocity
    f64 bn = unit'normal `x` b.velocity
    f64 bt = unit'tangent `x` b.velocity

    f64 anp = (an * (a.mass - b.mass) + 2.0 * b.mass * bn) / (a.mass + b.mass)
    f64 atp = at
    f64 bnp = (bn * (a.mass - b.mass) + 2.0 * a.mass * an) / (a.mass + b.mass)
    f64 btp = bt

    Vector'2d a'result = a
    a'result.velocity = anp * unit'normal + atp + unit'tangent
    Vector'2d b'result = b
    b'result.velocity = bnp * unit'normal + btp + unit'tangent

    return (a'result b'result)

[Particle] -> [Particle]
move'particles particles delta'time =
collide'particles particles =
    result :[Particle] = particles
    last'index :u64 = ((len result) - 1)
    for i in 0 .. last'index:
        for j in i+1 .. last'index:
            

```