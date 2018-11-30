### Description
For example, the Expression2 snippets below are equivalent and are also presented [how they are used in E2 `Chip` here](https://github.com/dvdvideo1234/E2PistonTiming/blob/master/data/Expression2/equivalent.txt) with a top piston configuration of `55.306` degrees as a number and vector. The value of `VBER` is actually the same angle but represented as a local vector relative to the crankshaft. The value `Base` is the base prop of your engine that your crankshaft is axised to and `Chip` is the entity based to which the bearing is calculated. Whatever bearing data type you prefer to represent the bearing either number or vector it is due to a way of preference. The piston configuration properties are described below with a tutorial on how to create a piston, define bearing and use it as needed. The execution speed scaled `1..10`:

### When using bearing data as a number ![](https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-n.png)
#### Sign timing (1)
Initialization:  
`Shaft:setPistonSign(1, 55.306)`  
Usage:  
`BER = Chip:bearing(GPS)`  
`Shaft:getPiston(1, BER)`  

#### Wave timing (10)
Initialization:  
`Shaft:setPistonWave(1, 55.306)`  
Usage:  
`BER = Chip:bearing(GPS)`  
`Shaft:getPiston(1, BER)`  

#### Symmetrical triangular ramp timing (3)
Initialization:  
`Shaft:setPistonRamp(1, 55.306)`  
Usage:  
`BER = Chip:bearing(GPS)`  
`Shaft:getPiston(1, BER)`  

### When using bearing data as a vector ![](https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-v.png)
#### Cross product sign timing (6)
Initialization:  
`VBER = vec(0.601048110939,-0.79921284295,0)`
`Shaft:setPistonSignX(1,vec(-1,0,0),vec(0,1,0),Base)`  
Usage:  
`BER = VBER:rotate(Shaft:angles())`  
`Shaft:getPiston(1, BER)`  

#### Cross product wave timing (5)
Initialization:  
`VBER = vec(0.601048110939,-0.79921284295,0)`  
`Shaft:setPistonWaveX(1,vec(-1,0,0),vec(0,1,0),Base)`  
Usage:  
`BER = VBER:rotate(Shaft:angles())`  
`Shaft:getPiston(1, BER)`  