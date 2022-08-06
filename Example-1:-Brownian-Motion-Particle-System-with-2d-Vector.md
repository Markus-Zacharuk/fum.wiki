# Introduction

Warning: This code is not tested. I simply converted a graphical simulation from c++ to fun.

# Code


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

(Particle Particle) -> ( Vector'2d Vector'2d)
`collide'with` a b =
    if distance b.poistion a.position > a.radius + b.radius:
        return (a.velocity b.velocity)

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

    return ((anp * unit'normal + atp + unit'tangent) (bnp * unit'normal + btp + unit'tangent))

[Particle] -> [Particle]
collide'particles particles =
    result :[Particle] = particles
    last'index :u64 = ((len result) - 1)
    for i in 0 .. last'index:
        for j in i+1 .. last'index:
            (result[i].velocity result[j].velocity) = result[i] `collide'with` result[j]
    return result
            
i64 -> [Particle]
create'particles number =
    [Particle] result
    for i in 1 .. number:
        append result (particle (random'float -1000.0 1000.0) (random'float -100.0 100.0) 10.0 10.0)
    return result

nil -> nil
main =
    [Particle] particles = create'particles 1000
    while true:
        particles = move'particles particles 1.0
        particles = collides'particles particles

```