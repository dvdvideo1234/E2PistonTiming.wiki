### About making engines

It is always nice if your engine crankshaft is the actual [Expression2][ref-e2] chip, so you will have internal parameterization for calculating the pistons control angle directions, rather than dedicated props which do the exact thing like a line of [Expression2][ref-e2] code does. A good example of that is replacing the [GPS][ref-gps] of the piston with a local offset vector relative to the engine's base entity. The internal routine data type can be either `number` ![][ref-n]
or a `vector` ![][ref-n] ( seen after the routine `ID` ) and depends on how the internal calculations are handled:

[![](http://img.youtube.com/vi/lRTNCEyE-Bk/1.jpg)](http://www.youtube.com/watch?v=lRTNCEyE-Bk "")
[![](http://img.youtube.com/vi/lRTNCEyE-Bk/2.jpg)](http://www.youtube.com/watch?v=lRTNCEyE-Bk "")
[![](http://img.youtube.com/vi/lRTNCEyE-Bk/3.jpg)](http://www.youtube.com/watch?v=lRTNCEyE-Bk "")

**If you use the bearing from the piston's nearest point then its rotation [becomes reversed][ref-yt-referse]**

### Sign timed piston `[1]` ![][ref-n]
When you want to use the internal piston functionality, the first thing you must do is attach a piston to the [entity][ref-entity], which your pistons are roped to. You must use the piston's starting angle, which can be provided by your shaft bearing relative to the wire [GPS][ref-gps]. The angle format used is `0/180/-180/0` Rotate the crankshaft so that the piston you are timing goes to the position where its distance to the crankshaft is the longest. Save the angle that the [E2][ref-e2] [GPS][ref-gps] [bearing][ref-bearing] provides. Let's say the value is `45` degrees, so to attach a piston you must use a key and the starting angle above. There are a bunch of options for the piston force function. The first one is a sign function so you can call:
```lua
<entity_shaft>:setPistonSign(<key>, <angle_top>)
```
Where `<entity_shaft>` is the entity reference to the engine crankshaft and `<key>` is the key that stores the piston information that can be either `string` ![image][ref-s] or a `number` ![image][ref-n]. The second argument `<angle_top>` represents ( `45` in the example: `Shaft:setPistonSign("Red", 45)` ) the [bearing amount][ref-bearing] which you've sampled using the method above ( by rotating the crankshaft so the piston goes to its farthest point )

### Sine wave timed piston `[2]` ![][ref-n]
If you need to use a waveform function for your pistons, this will produce smoother rotation of your engine. The option calculates the [`math.sin()`][ref-sine] function internally so it might be slower:
```lua
<entity_shaft>:setPistonWave(<key>, <angle_top>)
```

### Cross-product timed piston `[3]` ![][ref-v]
The third and fourth options are using vector [cross-product][ref-cross] [timings][ref-timing] for the [pistons][ref-piston] if you wish to use it then you must call:
```lua
setPistonBase(<entity_base>)
setPistonAxis(<vector_axis>)
setPistonMark(<vector_mark>)
<entity_shaft>:setPistonWaveX(<key>, <vector_top>)
```
By entering the first three lines, you store the process parameters `<entity_base>`, `<vector_mark>` and `<vector_axis>` globally for the given expression chip. The `<key>` parameter you know what it does ( as described above ) and will not be explained further. The `<vector_top>` is the vector equivalent of above API's `<angle_top>` is a local vector relative to the entity `<entity_base>`, which points to the top direction of the piston stroke. The `<entity_base>` is the base prop you have been using for constraining everything to ( e.g. `sliders`, `ball-sockets`, `axes`, but **NOT** `ropes` ) a.k.a. the engine main prop. The `<vector_axis>` parameter is the local axis relative to `<entity_base>` that the cross product must be compared with. The parameter `<entity_shaft>` is the engine crankshaft entity e.g. the one that pistons rotate by going up and down. This results in a [waveform][ref-sine] like the one below:  
![img-cross][ref-cross]

### Cross-product sign timed piston `[4]` ![][ref-v]
For obtaining a [sign][ref-sign] output, initialize the piston as `setPistonSignX`. By doing that you are forcing the API to use a sign function on the dot product result between the cross product and the local axis.

### Ramp timed piston `[5]` ![][ref-n]
If you want to obtain a [ramp][ref-ramp] piston signal, you must use the following.
This piston mode works kinda like a [sine][ref-sine] but uses [triangilar][ref-tri] control signal instead where the maximum absolute is achieved at `+90/-90` degrees relative to the highest piston point and a minimum at `+180/-180/0` degrees.
```lua
<entity_shaft>:setPistonRamp(<key>, <angle_top>)
```
### Trochoid timed piston `[6]` ![][ref-n]
You can use this operating mode to obtain a half-circle [trochoid-like][ref-troc] output signal. In this mode, every period is positive half-circle in the positive half-period and so does the negative in the negative half-period.
```lua
<entity_shaft>:setPistonTroc(<key>, <angle_top>)
```

### Power coefficient timed piston `[7]`. Default is `N = 10` ![][ref-n]
You can use this operation mode to obtain an [X^N][ref-expo] output signal, where for different `N` you will have different output signal functions. The power coefficient `N` is bind to the value `<pow_coef>`. The initializer which misses this extra parameter defaults it to `N = 0.5` internally:
```lua
-- You can create a piston with coefficient N = 10
<entity_shaft>:setPistonPowr(<key>, <angle_top>)

-- You can use the global E2 coefficient ( Default is N = 10 )
setPistonTune(<pow_coef>)
<entity_shaft>:setPistonPowr(<key>, <angle_top>)

-- You can create a piston with its own coefficient 
<entity_shaft>:setPistonPowr(<key>, <angle_top>, <pow_coef>)
```

### Exponential coefficient timed piston `[8]`. Default is `N = 10` ![][ref-n]
You can use this operation mode to obtain an [exponential][ref-expo] output signal, where for different `N` you will have different output signal functions. The exponential coefficient `N` is bind to the value `<exp_coef>`. The initializer which misses this extra parameter defaults it to `N = 10` internally:
```lua
-- You can create a piston with coefficient N = 10
<entity_shaft>:setPistonExpo(<key>, <angle_top>)

-- You can use the global E2 coefficient ( Default is N = 10 )
setPistonTune(<exp_coef>)
<entity_shaft>:setPistonExpo(<key>, <angle_top>)

-- You can create a piston with its own coefficient 
<entity_shaft>:setPistonExpo(<key>, <angle_top>, <exp_coef>)
```

### Logarithmic coefficient timed piston `[9]`. Defaut is `N = 10` ![][ref-n]
You can use this operation mode to obtain an [logarithmic][ref-logn] output signal, where for different `N` you will have different output signal functions. The logarithmic coefficient `N` is bind to the value `<log_coef>`. The initializer which misses this extra parameter defaults it to `N = 10` internally:
```lua
-- You can create a piston with coefficient N = 10
<entity_shaft>:setPistonLogn(<key>, <angle_top>)

-- You can use the global E2 coefficient ( Default is N = 10 )
setPistonTune(<log_coef>)
<entity_shaft>:setPistonLogn(<key>, <angle_top>)

-- You can create a piston with its own coefficient 
<entity_shaft>:setPistonLogn(<key>, <angle_top>, <log_coef>)
```
### Trapezoidal coefficient timed piston `[10]`. Defaut is `N = 10` ![][ref-n]
You can use this operation mode to obtain an [trapezoidal][ref-trapez] output signal, where for different `N` you will have different output signal functions. The trapezoidal coefficient `N` is bind to the value `<trp_coef>`. The initializer which misses this extra parameter defaults it to `N = 10` internally:
```lua
-- You can create a piston with coefficient N = 10
<entity_shaft>:setPistonTrpz(<key>, <angle_top>)

-- You can use the global E2 coefficient ( Default is N = 10 )
setPistonTune(<trp_coef>)
<entity_shaft>:setPistonTrpz(<key>, <angle_top>)

-- You can create a piston with its own coefficient 
<entity_shaft>:setPistonTrpz(<key>, <angle_top>, <trp_coef>)
```

### Calculation of the forces
If you wonder how the piston forces are calculated and what laws and functions they use, you can take a look at [this demo][ref-demo] or see [this image][ref-g] ( I know [I suck at this][ref-d] :D ) where the `peaks` being `pushing` piston is defined as `+1`, the `pulling` piston with `-1` and the `valleys` being encoded with `0` in general. This is done so every piston initialization must rotate the crankshaft in the same direction and no force is being applied when the piston is in the top or bottom position. For the control functions, the maximum force is obtained at `+90` and `-90` degrees relative to the top marker origin.

### Output signal chart
All the piston modes can be seen in the chart below, where piston internal signals are situated.
Sign ![image][ref-BLUE], sine-wave ![image][ref-red], triangular ![image][ref-GREEN], trochoid ![image][ref-CYAN], power `N = 0.5` ![image][ref-MAGEN], exponential and logarithmic with default `N = 10` ![image][ref-YELLOW]
![image][ref-modes]

### How does the power coefficient affects the output signal
This parameter is a positive number that controls how close the graph will be either to the [sign][ref-sign] or the [impulse][ref-impulse] timing. As the value goes up to its maximum amount of `500`, so more [impulse][ref-impulse] like the timing gets and as for numbers closer to `0`, so does [sign][ref-sign]. If the value becomes `0`, the output is [sign][ref-sign], if the value is `1` the output is [ramp][ref-ramp], so make sure you pick the value correctly or just use the predefined initializer if you do not bother doing that. The output function for different values of `N` ( def. `N = 10` ) is shown in the figure below:
![image][ref-coefpow]

### How does the exponential coefficient affects the output signal
This parameter is a positive number that controls how close the graph will be either to the [sign][ref-sign] or the [ramp][ref-ramp] timing. As the value goes up to its maximum amount of `500`, so more [sign][ref-sign] like the timing gets and as for numbers closer to `0`, so does [ramp][ref-ramp]. If the value becomes `0`, the output is [ramp][ref-ramp], so make sure you pick the value correctly or just use the predefined initializer if you do not bother doing that. The output function for different values of `N` ( def. `N = 10` ) is shown in the figure below:
![image][ref-coefexp]

### How does the logarithmic coefficient affects the output signal
This parameter is a positive number that controls how close the graph will be either to the [sign][ref-sign] or the [ramp][ref-ramp] timing. As the value goes up to its maximum amount of `500`, so more [sign][ref-sign] like the timing gets and as for numbers closer to `0`, so does [ramp][ref-ramp]. If the value becomes `0`, the output is [ramp][ref-ramp], so make sure you pick the value correctly or just use the predefined initializer if you do not bother doing that. The output function for different values of `N` ( def. `N = 10` ) is shown in the figure below:
![image][ref-coeflog]

### How does the trapezoidal coefficient affects the output signal
This parameter is a positive number greater or equal to `1` that controls how close the graph will be either to the [ramp][ref-ramp] or the [sign][ref-sign] timing. As the value goes up to its maximum amount of `500`, so more [sign][ref-sign] like the timing gets and as for numbers closer to `1`, so does [ramp][ref-ramp]. If the value is contained in the interval from `0` to `1` the output is [ramp][ref-ramp], so make sure you pick the value correctly or just use the predefined initializer if you do not bother doing that. The output function for different values of `N` ( def. `N = 10` ) is shown in the figure below:
![image][ref-trapez]

[ref-red]: https://via.placeholder.com/15x15.png/ff0000/000000?text=RED
[ref-GREEN]: https://via.placeholder.com/15x15.png/00ff00/000000?text=GREEN
[ref-BLUE]: https://via.placeholder.com/15x15.png/0000ff/000000?text=BLUE
[ref-YELLOW]: https://via.placeholder.com/15x15.png/ffff00/000000?text=YELLOW
[ref-CYAN]: https://via.placeholder.com/15x15.png/00ffff/000000?text=CYAN
[ref-MAGEN]: https://via.placeholder.com/15x15.png/ff00ff/000000?text=MAGEN
[ref-impulse]: https://en.wikipedia.org/wiki/Dirac_delta_function
[ref-modes]: https://raw.githubusercontent.com/dvdvideo1234/E2PistonTiming/master/data/e2pistontiming/tools/pictures/all_modes.PNG
[ref-coefexp]: https://raw.githubusercontent.com/dvdvideo1234/E2PistonTiming/master/data/e2pistontiming/tools/pictures/exponential_coefficient.PNG
[ref-trapez]: https://raw.githubusercontent.com/dvdvideo1234/E2PistonTiming/master/data/e2pistontiming/tools/pictures/trapezoidal_coefficient.PNG
[ref-coeflog]: https://raw.githubusercontent.com/dvdvideo1234/E2PistonTiming/master/data/e2pistontiming/tools/pictures/logarithmic_coefficient.PNG
[ref-coefpow]: https://raw.githubusercontent.com/dvdvideo1234/E2PistonTiming/master/data/e2pistontiming/tools/pictures/power_coefficient.PNG
[ref-expo]: https://en.wikipedia.org/wiki/Exponentiation
[ref-logn]: https://en.wikipedia.org/wiki/Logarithm
[ref-root]: https://en.wikipedia.org/wiki/Square_root
[ref-troc]: https://en.wikipedia.org/wiki/Trochoid
[ref-demo]: https://github.com/pkulchenko/ZeroBraneEduPack/blob/master/control-samples/piston.lua
[ref-yt-referse]: https://youtu.be/_J7DAFFSeQM?t=5m6s
[ref-piston]: https://en.wikipedia.org/wiki/Piston
[ref-timing]: https://en.wikipedia.org/wiki/Ignition_timing
[ref-entity]: http://wiki.garrysmod.com/page/Category:Entity
[ref-gps]: https://github.com/wiremod/wire/blob/master/lua/entities/gmod_wire_gps.lua
[ref-e2]: https://github.com/wiremod/wire/wiki/Expression-2
[ref-bearing]: https://github.com/wiremod/wire/blob/1174ae853999ad95cb683bc4d58c2b304275de8b/lua/entities/gmod_wire_expression2/core/entity.lua#L238
[ref-sign]: https://en.wikipedia.org/wiki/Sign_function
[ref-tri]: https://en.wikipedia.org/wiki/Triangle_wave
[ref-ramp]: https://en.wikipedia.org/wiki/Ramp_function
[ref-sine]: https://en.wikipedia.org/wiki/Sine
[ref-cross]: https://raw.githubusercontent.com/dvdvideo1234/E2PistonTiming/master/data/e2pistontiming/tools/pictures/cross-product.gif
[ref-d]: https://en.wikipedia.org/wiki/Drawing
[ref-v]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-v.png
[ref-n]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-n.png
[ref-s]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-s.png
[ref-g]: https://raw.githubusercontent.com/dvdvideo1234/E2PistonTiming/master/data/e2pistontiming/tools/pictures/piston_sign.jpg