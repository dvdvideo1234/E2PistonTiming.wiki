It is always nice if your engine crankshaft is the actual Expression2 chip, so you will have internal parameterization for calculating the pistons control angle directions, rather than dedicated props which do the exact thing like a line of Expression2 code does. A good example of that is replacing the [GPS](https://github.com/wiremod/wire/blob/master/lua/entities/gmod_wire_gps.lua) of the piston with a local offset vector relative to the engine's base entity:

[![](http://img.youtube.com/vi/lRTNCEyE-Bk/1.jpg)](http://www.youtube.com/watch?v=lRTNCEyE-Bk "")
[![](http://img.youtube.com/vi/lRTNCEyE-Bk/2.jpg)](http://www.youtube.com/watch?v=lRTNCEyE-Bk "")
[![](http://img.youtube.com/vi/lRTNCEyE-Bk/3.jpg)](http://www.youtube.com/watch?v=lRTNCEyE-Bk "")

**If you use the bearing from the piston's nearest point then its rotation [becomes reversed](https://youtu.be/_J7DAFFSeQM?t=5m6s)**

When you want to use the internal piston functionality, the first thing you must do is attach a piston to the [entity](http://wiki.garrysmod.com/page/Category:Entity), which your pistons are roped to. You must use the piston's starting angle, which can be provided by your shaft bearing relative to the wire [GPS](http://wiki.garrysmod.com/page/Entity/GetPos). The angle format used is `0/180/-180/0` Rotate the crankshaft so that the piston your are timing goes to the position where its distance to the crankshaft is the longest. Save the angle that the [E2](https://github.com/wiremod/wire/wiki/Expression-2) [GPS](https://github.com/wiremod/wire/blob/master/lua/entities/gmod_wire_gps.lua) [bearing](https://github.com/wiremod/wire/blob/1174ae853999ad95cb683bc4d58c2b304275de8b/lua/entities/gmod_wire_expression2/core/entity.lua#L238) provides. Let's say the value is `45` degrees, so to attach a piston you must use a key and the starting angle above. There are a bunch of options for the piston force function. The first one is a sign function so you can call:
```
Shaft:setPistonSign(<key>, <angle_top>)
```
Where `<key>` is the key which stores the piston information it can be a string ![image][ref-s] or a number ![image][ref-n]. The second argument `<angle_top>` represents ( `45` in the example: `Shaft:setPistonSign("Red",45)` ) the bearing amount which you've sampled using the method above ( by rotating the crankshaft so the piston goes to its farthest point ). If you need to use a waveform function for your pistons, this will produce smoother rotation of your engine. The option calculates the [`sin()`](https://en.wikipedia.org/wiki/Sine) function internally so it might be slower:
```
Shaft:setPistonWave(<key>, <angle_top>)
```
The third option is using vector cross-product timings for the pistons timings If you wish to use it then you must call:
```
Shaft:setPistonWaveX(<key>, <vector_top>, <vector_axis>, <entity_base>)
```
The first parameter you know what it does ( as described above ) and will not be explained further. The `<vector_top>` is the vector equivalent of above API's `<angle_top>` is local vector relative to the entity `<entity_base>`, which points to the top direction of the piston. The `<entity_base>` is the base prop you have been using for constraining everything to ( e.g. sliders, ball-sockets, axes, but **NO** ropes ) a.k.a. the engine main prop. The `<vector_axis>` parameter is the local axis that the cross product must be compared with. This will result in [waveform](https://en.wikipedia.org/wiki/Sine) output like the one below:
![img-cross](https://upload.wikimedia.org/wikipedia/commons/6/6e/Cross_product.gif)  
For obtaining a [sign](https://en.wikipedia.org/wiki/Sign_function) output, initialize the piston as `setPistonSignX`. By doing that you are forcing the API to use a sign function on the dot product result between the cross product and the local axis.

If you want to obtain a [ramp](https://en.wikipedia.org/wiki/Ramp_function) piston signal, you must use the following.
This piston mode works kinda like a [sine](https://en.wikipedia.org/wiki/Sine) but uses [triangilar](https://en.wikipedia.org/wiki/Triangle_wave) control signal instead where the maximum module is achieved at `+90/-90` degrees relative to the highest piston point and a minimum at `+180/-180/0` degrees.
```
Shaft:setPistonRamp(<key>, <angle_top>)
```
If you wonder how the piston forces are calculated and what laws and functions they use, you can see below where the pushing piston is defined as `+1` and the pulling piston with `-1` in general. This is done so every piston initialization must rotate the crankshaft in the same direction. Take a look at the diagram below ( I know [I suck at this][ref-d] :D ):
![img-diagram][ref-g]

[ref-d]: https://en.wikipedia.org/wiki/Drawing
[ref-n]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-n.png
[ref-s]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-s.png
[ref-g]: https://raw.githubusercontent.com/dvdvideo1234/E2PistonTiming/master/data/pictures/piston_sign.jpg