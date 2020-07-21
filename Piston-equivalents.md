### Description
For example, the Expression2 snippets below are equivalent and are also presented
[how they are used in E2 `Chip` here][ref-e2-equ] with a top piston configuration of
`55.306` degrees as a number ![][ref-n] and vector ![][ref-v] internals. The value of `Shaft:cnvPistonMark()`
as `VBER` is actually the same angle but represented as a local vector relative to the crankshaft,
which is later converted to one relative to the `Base` entity for efficiency ( Otherwise all the top
piston vectors must be converted to the `Shaft` or all to be converted to world-space rather than
local ). The value `Base` is the base prop of your engine that your crankshaft is constrained to via
an axis and `Shaft` is the entity based on which the bearing is calculated. Whatever bearing data type
you prefer to represent the bearing either number or vector it is due to a way of preference. The piston
configuration properties are described below with a tutorial on how to create a piston, define bearing
and use it as needed. The execution speed scaled `1..10`:

### When using bearing data as a number ![][ref-n]

#### Sign timing (`1`) `Mode = 1`
Initialization:

```lua
Shaft:setPistonSign(1, 55.306)
```

Usage:

```lua
BER = Chip:bearing(GPS)
Shaft:getPiston(1, BER)
Shaft:getPiston(2, BER)
Shaft:getPiston(N, BER)
```

#### Wave timing (`10`) `Mode = 2`
Initialization:

```lua
Shaft:setPistonWave(1, 55.306)
```

Usage:

```lua
BER = Chip:bearing(GPS)
Shaft:getPiston(1, BER)
Shaft:getPiston(2, BER)
Shaft:getPiston(N, BER)
```

#### Symmetrical triangular ramp timing (`3`) `Mode = 5`
Initialization:

```lua
Shaft:setPistonRamp(1, 55.306)
```

Usage:

```lua
BER = Chip:bearing(GPS)
Shaft:getPiston(1, BER)
Shaft:getPiston(2, BER)
Shaft:getPiston(N, BER)
```

### When using bearing data as a vector ![][ref-v]

#### Cross product sign timing (`6`) `Mode = 4`
Initialization:

```lua
Shaft = entity()
setPistonBase(Shaft:isConstrainedTo("axis"))
setPistonAxis(0.601048110939, -0.79921284295, 0)
setPistonMark(0,0,1)
Shaft:setPistonSignX(1, vec(0,1,0))
```

Usage:

```lua
BER = Shaft:cnvPistonMark()
Shaft:getPiston(1, BER)
Shaft:getPiston(2, BER)
Shaft:getPiston(N, BER)
```

#### Cross product wave timing (`5`) `Mode = 3`
Initialization:

```lua
Shaft = entity()
setPistonBase(Shaft:isConstrainedTo("axis"))
setPistonAxis(0.601048110939, -0.79921284295, 0)
setPistonMark(0,0,1)
Shaft:setPistonSignX(1, vec(0,1,0))
```

Usage:

```lua
BER = Shaft:cnvPistonMark()
Shaft:getPiston(1, BER)
Shaft:getPiston(2, BER)
Shaft:getPiston(N, BER)
```

[ref-e2-equ]: https://github.com/dvdvideo1234/E2PistonTiming/blob/master/data/Expression2/equivalent.txt
[ref-n]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-n.png
[ref-v]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-v.png