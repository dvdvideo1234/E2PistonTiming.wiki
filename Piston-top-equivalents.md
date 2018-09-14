### Description
For example, the Expression2 snippets below are equivalent and are also presented [how they are used in E2 `Chip` here](https://github.com/dvdvideo1234/E2PistonTiming/blob/master/data/Expression2/equivalent.txt) using a top piston configuration of `55.306` degrees as a number and vector. The value of `VBER` is actually the same angle but represented as a local vector relative to the crankshaft. The value `Base` is the base prop of your engine that your crankshaft is axised to and `Chip` is the entity based to which the bearing is calculated. Whatever bearing data type you prefer to represent the bearing either number or vector it is due to a way of preference.

### When using bearing data as a number ![](https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-n.png)
#### Sign timing
Initialization:  
`Chip:setPistonSign(1, 55.306)`  
Usage:  
`BER = Chip:bearing(GPS)`  
`Chip:getPiston(1, BER)`  

#### Wave timing
Initialization:  
`Chip:setPistonWave(1, 55.306)`  
Usage:  
`BER = Chip:bearing(GPS)`  
`Chip:getPiston(1, BER)`  

#### Symmetrical triangular ramp timing
Initialization:  
`Chip:setPistonRamp(1, 55.306)`  
Usage:  
`BER = Chip:bearing(GPS)`  
`Chip:getPiston(1, BER)`  

### When using bearing data as a string ![](https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-s.png)
#### Cross product sign timing
Initialization:  
`VBER = vec(0.601048110939,-0.79921284295,0)`
`Chip:setPistonSignX(1,vec(-1,0,0),vec(0,1,0),Base)`  
Usage:  
`BER = VBER:rotate(Chip:angles())`  
`Chip:getPiston(1, BER)`  

#### Cross product wave timing
Initialization:  
`VBER = vec(0.601048110939,-0.79921284295,0)`  
`Chip:setPistonWaveX(1,vec(-1,0,0),vec(0,1,0),Base)`  
Usage:  
`BER = VBER:rotate(Chip:angles())`  
`Chip:getPiston(1, BER)`  