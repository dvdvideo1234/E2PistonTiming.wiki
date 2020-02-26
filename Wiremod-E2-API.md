|              Entity extensions               | Out | Description |
|:---------------------------------------------|:---:|:------------|
|![image][ref-e]:`allPiston`(![image][ref-xxx])|![image][ref-n]|Returns the count of all piston keys|
|![image][ref-e]:`clrPiston`(![image][ref-xxx])|![image][ref-e]|Clears the pistons from the expression chip|
|![image][ref-e]:`cntPiston`(![image][ref-xxx])|![image][ref-n]|Returns the count of integer piston keys|
|![image][ref-e]:`cnvPistonMark`(![image][ref-xxx])|![image][ref-v]|Converts the crankshaft mark vector local to the base entity with general mark and base|
|![image][ref-e]:`cnvPistonMark`(![image][ref-e])|![image][ref-v]|Converts the crankshaft mark vector local to the base entity with general mark and local base|
|![image][ref-e]:`cnvPistonMark`(![image][ref-n],![image][ref-n],![image][ref-n])|![image][ref-v]|Converts the crankshaft mark vector local to the base entity with local `X`, `Y`, `Z` mark and general base|
|![image][ref-e]:`cnvPistonMark`(![image][ref-v])|![image][ref-v]|Converts the crankshaft mark vector local to the base entity with local mark and general base|
|![image][ref-e]:`cnvPistonMark`(![image][ref-v],![image][ref-e])|![image][ref-v]|Converts the crankshaft mark vector local to the base entity with local mark and local base|
|![image][ref-e]:`getPiston`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the piston bearing timing by an integer key|
|![image][ref-e]:`getPiston`(![image][ref-n],![image][ref-v])|![image][ref-n]|Returns the piston vector timing by an integer key|
|![image][ref-e]:`getPiston`(![image][ref-s],![image][ref-n])|![image][ref-n]|Returns the piston bearing timing by a string key|
|![image][ref-e]:`getPiston`(![image][ref-s],![image][ref-v])|![image][ref-n]|Returns the piston vector timing by a string key|
|![image][ref-e]:`getPistonAxis`(![image][ref-xxx])|![image][ref-v]|Returns the expression chip general axis local vector using number `X`|
|![image][ref-e]:`getPistonAxis`(![image][ref-n])|![image][ref-v]|Returns the shaft rotation axis by an integer key|
|![image][ref-e]:`getPistonAxis`(![image][ref-s])|![image][ref-v]|Returns the shaft rotation axis by a string key|
|![image][ref-e]:`getPistonBase`(![image][ref-xxx])|![image][ref-e]|Returns the expression chip general base entity using no arguments|
|![image][ref-e]:`getPistonMark`(![image][ref-xxx])|![image][ref-v]|Returns the expression chip general rotation mark local vector using no arguments|
|![image][ref-e]:`getPistonMax`(![image][ref-n])|![image][ref-n]|Returns the piston number highest point parameter by an integer key|
|![image][ref-e]:`getPistonMax`(![image][ref-s])|![image][ref-n]|Returns the piston number highest point parameter by a string key|
|![image][ref-e]:`getPistonMaxX`(![image][ref-n])|![image][ref-v]|Returns the piston vector highest point parameter by an integer key|
|![image][ref-e]:`getPistonMaxX`(![image][ref-s])|![image][ref-v]|Returns the piston vector highest point parameter by a string key|
|![image][ref-e]:`getPistonMin`(![image][ref-n])|![image][ref-n]|Returns the piston number lowest point parameter by an integer key|
|![image][ref-e]:`getPistonMin`(![image][ref-s])|![image][ref-n]|Returns the piston number lowest point parameter by a string key|
|![image][ref-e]:`getPistonMinX`(![image][ref-n])|![image][ref-v]|Returns the piston vector lowest point parameter by an integer key|
|![image][ref-e]:`getPistonMinX`(![image][ref-s])|![image][ref-v]|Returns the piston vector lowest point parameter by a string key|
|![image][ref-e]:`getPistonTune`(![image][ref-n])|![image][ref-n]|Returns the piston tuning [`coefficient`](https://en.wikipedia.org/wiki/Coefficient) by an integer key|
|![image][ref-e]:`getPistonTune`(![image][ref-s])|![image][ref-n]|Returns the piston tuning [`coefficient`](https://en.wikipedia.org/wiki/Coefficient) by a string key|
|![image][ref-e]:`isPistonExpo`(![image][ref-n])|![image][ref-n]|Returns flag if the piston is in [`exponential`](https://en.wikipedia.org/wiki/Exponentiation) mode by an integer key|
|![image][ref-e]:`isPistonExpo`(![image][ref-s])|![image][ref-n]|Returns flag if the piston is in [`exponential`](https://en.wikipedia.org/wiki/Exponentiation) mode by a string key|
|![image][ref-e]:`isPistonRamp`(![image][ref-n])|![image][ref-n]|Returns flag if the piston is in [`triangular`](https://en.wikipedia.org/wiki/Triangle_wave) mode by an integer key|
|![image][ref-e]:`isPistonRamp`(![image][ref-s])|![image][ref-n]|Returns flag if the piston is in [`triangular`](https://en.wikipedia.org/wiki/Triangle_wave) mode by a string key|
|![image][ref-e]:`isPistonRoot`(![image][ref-n])|![image][ref-n]|Returns flag if the piston is in [`square root`](https://en.wikipedia.org/wiki/Square_root) mode by an integer key|
|![image][ref-e]:`isPistonRoot`(![image][ref-s])|![image][ref-n]|Returns flag if the piston is in [`square root`](https://en.wikipedia.org/wiki/Square_root) mode by a string key|
|![image][ref-e]:`isPistonSign`(![image][ref-n])|![image][ref-n]|Returns flag if the piston is in [`sign`](https://en.wikipedia.org/wiki/Sign_function) mode by an integer key|
|![image][ref-e]:`isPistonSign`(![image][ref-s])|![image][ref-n]|Returns flag if the piston is in [`sign`](https://en.wikipedia.org/wiki/Sign_function) mode by a string key|
|![image][ref-e]:`isPistonSignX`(![image][ref-n])|![image][ref-n]|Returns flag if the piston is in [`cross product`](https://en.wikipedia.org/wiki/Cross_product) [`sign`](https://en.wikipedia.org/wiki/Sign_function) mode by an integer key|
|![image][ref-e]:`isPistonSignX`(![image][ref-s])|![image][ref-n]|Returns flag if the piston is in [`cross product`](https://en.wikipedia.org/wiki/Cross_product) [`sign`](https://en.wikipedia.org/wiki/Sign_function) mode by a string key|
|![image][ref-e]:`isPistonTroc`(![image][ref-n])|![image][ref-n]|Returns flag if the piston is in [`trochoid`](https://en.wikipedia.org/wiki/Trochoid) mode by an integer key|
|![image][ref-e]:`isPistonTroc`(![image][ref-s])|![image][ref-n]|Returns flag if the piston is in [`trochoid`](https://en.wikipedia.org/wiki/Trochoid) mode by a string key|
|![image][ref-e]:`isPistonWave`(![image][ref-n])|![image][ref-n]|Returns flag if the piston is in [`wave`](https://en.wikipedia.org/wiki/Sine) mode by an integer key|
|![image][ref-e]:`isPistonWave`(![image][ref-s])|![image][ref-n]|Returns flag if the piston is in [`wave`](https://en.wikipedia.org/wiki/Sine) mode by a string key|
|![image][ref-e]:`isPistonWaveX`(![image][ref-n])|![image][ref-n]|Returns flag if the piston is in [`cross product`](https://en.wikipedia.org/wiki/Cross_product) [`wave`](https://en.wikipedia.org/wiki/Sine) mode by an integer key|
|![image][ref-e]:`isPistonWaveX`(![image][ref-s])|![image][ref-n]|Returns flag if the piston is in [`cross product`](https://en.wikipedia.org/wiki/Cross_product) [`wave`](https://en.wikipedia.org/wiki/Sine) mode by a string key|
|![image][ref-e]:`remPiston`(![image][ref-n])|![image][ref-e]|Removes the piston by an integer key|
|![image][ref-e]:`remPiston`(![image][ref-s])|![image][ref-e]|Removes the piston by a string key|
|![image][ref-e]:`resPistonAxis`(![image][ref-xxx])|![image][ref-e]|Clears the expression chip general axis local vector using no arguments|
|![image][ref-e]:`resPistonBase`(![image][ref-xxx])|![image][ref-e]|Clears the expression chip general base entity using no arguments|
|![image][ref-e]:`resPistonMark`(![image][ref-xxx])|![image][ref-e]|Clears the expression chip general rotation mark local vector using no arguments|
|![image][ref-e]:`setPistonAxis`(![image][ref-n])|![image][ref-e]|Stores the expression chip general axis local vector using number `X`|
|![image][ref-e]:`setPistonAxis`(![image][ref-n],![image][ref-n])|![image][ref-e]|Stores the expression chip general axis local vector using numbers `X` and `Y`|
|![image][ref-e]:`setPistonAxis`(![image][ref-n],![image][ref-n],![image][ref-n])|![image][ref-e]|Stores the expression chip general axis local vector using numbers `X`, `Y` and `Z`|
|![image][ref-e]:`setPistonAxis`(![image][ref-r])|![image][ref-e]|Stores the expression chip general axis local vector using an array|
|![image][ref-e]:`setPistonAxis`(![image][ref-v])|![image][ref-e]|Stores the expression chip general axis local vector using a `3D` vector|
|![image][ref-e]:`setPistonAxis`(![image][ref-xv2])|![image][ref-e]|Stores the expression chip general axis local vector using a `2D` vector|
|![image][ref-e]:`setPistonBase`(![image][ref-xxx])|![image][ref-e]|Stores the expression chip general base entity using no arguments|
|![image][ref-e]:`setPistonBase`(![image][ref-e])|![image][ref-e]|Stores the expression chip general base entity using an entity|
|![image][ref-e]:`setPistonExpo`(![image][ref-n],![image][ref-n])|![image][ref-e]|Creates [`exponential`](https://en.wikipedia.org/wiki/Exponentiation) default [`coefficient`](https://en.wikipedia.org/wiki/Coefficient) `[10]` timed piston by an integer key and highest point angle in degrees|
|![image][ref-e]:`setPistonExpo`(![image][ref-n],![image][ref-n],![image][ref-n])|![image][ref-e]|Creates [`exponential`](https://en.wikipedia.org/wiki/Exponentiation) tuning [`coefficient`](https://en.wikipedia.org/wiki/Coefficient) `[0..100]` timed piston by an integer key and highest point angle in degrees|
|![image][ref-e]:`setPistonExpo`(![image][ref-s],![image][ref-n])|![image][ref-e]|Creates [`exponential`](https://en.wikipedia.org/wiki/Exponentiation) default [`coefficient`](https://en.wikipedia.org/wiki/Coefficient) `[10]` timed piston by a string key and highest point angle in degrees|
|![image][ref-e]:`setPistonExpo`(![image][ref-s],![image][ref-n],![image][ref-n])|![image][ref-e]|Creates [`exponential`](https://en.wikipedia.org/wiki/Exponentiation) tuning [`coefficient`](https://en.wikipedia.org/wiki/Coefficient) `[0..100]` timed piston by a string key and highest point angle in degrees|
|![image][ref-e]:`setPistonMark`(![image][ref-n])|![image][ref-e]|Stores the expression chip general rotation mark local vector using number `X`|
|![image][ref-e]:`setPistonMark`(![image][ref-n],![image][ref-n])|![image][ref-e]|Stores the expression chip general rotation mark local vector using numbers `X` and `Y`|
|![image][ref-e]:`setPistonMark`(![image][ref-n],![image][ref-n],![image][ref-n])|![image][ref-e]|Stores the expression chip general rotation mark local vector using numbers `X`, `Y` and `Z`|
|![image][ref-e]:`setPistonMark`(![image][ref-r])|![image][ref-e]|Stores the expression chip general rotation mark local vector using array|
|![image][ref-e]:`setPistonMark`(![image][ref-v])|![image][ref-e]|Stores the expression chip general rotation mark local vector using `3D` vector|
|![image][ref-e]:`setPistonMark`(![image][ref-xv2])|![image][ref-e]|Stores the expression chip general rotation mark local vector using `2D` vector|
|![image][ref-e]:`setPistonRamp`(![image][ref-n],![image][ref-n])|![image][ref-e]|Creates [`triangular`](https://en.wikipedia.org/wiki/Triangle_wave) timed piston by an integer key and highest point angle in degrees|
|![image][ref-e]:`setPistonRamp`(![image][ref-s],![image][ref-n])|![image][ref-e]|Creates [`triangular`](https://en.wikipedia.org/wiki/Triangle_wave) timed piston by a string key and highest point angle in degrees|
|![image][ref-e]:`setPistonRoot`(![image][ref-n],![image][ref-n])|![image][ref-e]|Creates [`square root`](https://en.wikipedia.org/wiki/Square_root) timed piston by an integer key and highest point angle in degrees|
|![image][ref-e]:`setPistonRoot`(![image][ref-s],![image][ref-n])|![image][ref-e]|Creates [`square root`](https://en.wikipedia.org/wiki/Square_root) timed piston by a string key and highest point angle in degrees|
|![image][ref-e]:`setPistonSign`(![image][ref-n],![image][ref-n])|![image][ref-e]|Creates [`sign`](https://en.wikipedia.org/wiki/Sign_function) timed piston by an integer key and highest point angle in degrees|
|![image][ref-e]:`setPistonSign`(![image][ref-s],![image][ref-n])|![image][ref-e]|Creates [`sign`](https://en.wikipedia.org/wiki/Sign_function) timed piston by a string key and highest point angle in degrees|
|![image][ref-e]:`setPistonSignX`(![image][ref-n],![image][ref-v])|![image][ref-e]|Creates [`cross product`](https://en.wikipedia.org/wiki/Cross_product) timed piston with [`sign`](https://en.wikipedia.org/wiki/Sign_function) output by an integer key and highest point local vector|
|![image][ref-e]:`setPistonSignX`(![image][ref-n],![image][ref-v],![image][ref-v])|![image][ref-e]|Creates [`cross product`](https://en.wikipedia.org/wiki/Cross_product) timed piston with [`sign`](https://en.wikipedia.org/wiki/Sign_function) output by an integer key, highest point local vector and axis vector|
|![image][ref-e]:`setPistonSignX`(![image][ref-s],![image][ref-v])|![image][ref-e]|Creates [`cross product`](https://en.wikipedia.org/wiki/Cross_product) timed piston with [`sign`](https://en.wikipedia.org/wiki/Sign_function) output by a string key and highest point local vector|
|![image][ref-e]:`setPistonSignX`(![image][ref-s],![image][ref-v],![image][ref-v])|![image][ref-e]|Creates [`cross product`](https://en.wikipedia.org/wiki/Cross_product) timed piston with [`sign`](https://en.wikipedia.org/wiki/Sign_function) output by a string key, highest point local vector and axis vector|
|![image][ref-e]:`setPistonTroc`(![image][ref-n],![image][ref-n])|![image][ref-e]|Creates [`trochoid`](https://en.wikipedia.org/wiki/Trochoid) timed piston by an integer key and highest point angle in degrees|
|![image][ref-e]:`setPistonTroc`(![image][ref-s],![image][ref-n])|![image][ref-e]|Creates [`trochoid`](https://en.wikipedia.org/wiki/Trochoid) timed piston by a string key and highest point angle in degrees|
|![image][ref-e]:`setPistonTune`(![image][ref-n])|![image][ref-e]|Stores the expression chip general [`exponential`](https://en.wikipedia.org/wiki/Exponentiation) tuning [`coefficient`](https://en.wikipedia.org/wiki/Coefficient) using number `C`|
|![image][ref-e]:`setPistonWave`(![image][ref-n],![image][ref-n])|![image][ref-e]|Creates [`wave`](https://en.wikipedia.org/wiki/Sine) timed piston by an integer key and highest point angle in degrees|
|![image][ref-e]:`setPistonWave`(![image][ref-s],![image][ref-n])|![image][ref-e]|Creates [`wave`](https://en.wikipedia.org/wiki/Sine) timed piston by a string key and highest point angle in degrees|
|![image][ref-e]:`setPistonWaveX`(![image][ref-n],![image][ref-v])|![image][ref-e]|Creates [`cross product`](https://en.wikipedia.org/wiki/Cross_product) timed piston with [`wave`](https://en.wikipedia.org/wiki/Sine) output by an integer key and highest point local vector|
|![image][ref-e]:`setPistonWaveX`(![image][ref-n],![image][ref-v],![image][ref-v])|![image][ref-e]|Creates [`cross product`](https://en.wikipedia.org/wiki/Cross_product) timed piston with [`wave`](https://en.wikipedia.org/wiki/Sine) output by an integer key, highest point local vector and axis vector|
|![image][ref-e]:`setPistonWaveX`(![image][ref-s],![image][ref-v])|![image][ref-e]|Creates [`cross product`](https://en.wikipedia.org/wiki/Cross_product) timed piston with [`wave`](https://en.wikipedia.org/wiki/Sine) output by a string key and highest point local vector|
|![image][ref-e]:`setPistonWaveX`(![image][ref-s],![image][ref-v],![image][ref-v])|![image][ref-e]|Creates [`cross product`](https://en.wikipedia.org/wiki/Cross_product) timed piston with [`wave`](https://en.wikipedia.org/wiki/Sine) output by a string key, highest point local vector and axis vector|

|Icon|Internal|External|Description|
|:---:|:---:|:---:|---|
|![image][ref-a]|`a`|`angle`|[`Angle`](https://en.wikipedia.org/wiki/Euler_angles) class|
|![image][ref-b]|`b`|`bone`|[`Bone`](https://github.com/wiremod/wire/wiki/Expression-2#Bone) class|
|![image][ref-c]|`c`|`complex`|[`Complex`](https://en.wikipedia.org/wiki/Complex_number) number|
|![image][ref-e]|`e`|`entity`|[`Entity`](https://en.wikipedia.org/wiki/Entity) class|
|![image][ref-xm2]|`xm2`|`matrix2`|[`Matrix`](https://en.wikipedia.org/wiki/Matrix_(mathematics)) 2x2|
|![image][ref-m]|`m`|`matrix`|[`Matrix`](https://en.wikipedia.org/wiki/Matrix_(mathematics)) 3x3|
|![image][ref-xm4]|`xm4`|`matrix4`|[`Matrix`](https://en.wikipedia.org/wiki/Matrix_(mathematics)) 4x4|
|![image][ref-n]|`n`|`number`|[`Number`](https://en.wikipedia.org/wiki/Number)|
|![image][ref-q]|`q`|`quaternion`|[`Quaternion`](https://en.wikipedia.org/wiki/Quaternion)|
|![image][ref-r]|`r`|`array`|[`Array`](https://en.wikipedia.org/wiki/Array_data_structure)|
|![image][ref-s]|`s`|`string`|[`String`](https://en.wikipedia.org/wiki/String_(computer_science)) class|
|![image][ref-t]|`t`|`table`|[`Table`](https://github.com/wiremod/wire/wiki/Expression-2#Table)|
|![image][ref-xv2]|`xv2`|`vector2`|[`Vector`](https://en.wikipedia.org/wiki/Euclidean_vector) 2D class|
|![image][ref-v]|`v`|`vector`|[`Vector`](https://en.wikipedia.org/wiki/Euclidean_vector) 3D class|
|![image][ref-xv4]|`xv4`|`vector4`|[`Vactor`](https://en.wikipedia.org/wiki/4D_vector) 4D class|
|![image][ref-xrd]|`xrd`|`ranger`|[`Ranger data`](https://github.com/wiremod/wire/wiki/Expression-2#BuiltIn_Ranger) class|
|![image][ref-xwl]|`xwl`|`wirelink`|[`Wire link`](https://github.com/wiremod/wire/wiki/Expression-2#Wirelink) class|
|![image][ref-xft]|`xft`|`ftrace`|[`Flash tracer`](https://github.com/dvdvideo1234/ControlSystemsE2/wiki/FTracer) class|
|![image][ref-xsc]|`xsc`|`stcontrol`|[`State controller`](https://github.com/dvdvideo1234/ControlSystemsE2/wiki/StControl) class|
|![image][ref-xxx]|`xxx`|`void`|[`Void`](https://en.wikipedia.org/wiki/Void_type) data type|

[ref-a]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-a.png
[ref-b]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-b.png
[ref-c]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-c.png
[ref-e]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-e.png
[ref-xm2]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xm2.png
[ref-m]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-m.png
[ref-xm4]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xm4.png
[ref-n]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-n.png
[ref-q]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-q.png
[ref-r]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-r.png
[ref-s]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-s.png
[ref-t]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-t.png
[ref-xv2]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xv2.png
[ref-v]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-v.png
[ref-xv4]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xv4.png
[ref-xrd]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xrd.png
[ref-xwl]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xwl.png
[ref-xft]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xft.png
[ref-xsc]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xsc.png
[ref-xxx]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xxx.png

