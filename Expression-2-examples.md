The internal [sign-timed](https://github.com/dvdvideo1234/E2PistonTiming/blob/master/data/Expression2/basics.txt) functionality calculates the piston reaction forces trigger just like the described function `function number doPiston(A, R)` with the difference that the three force conditions are separate functions and are assigned during piston creation. The `E2` interpreter setups the `B` and `IF` values only once and uses them in the dedicated conditions `A > 0`, `A < 0`, and `A = 0`.

For better performance consider combining pistons with the same initialization parameters. To do that please take a look at `T4` and `T9` their both top origin crankshaft angle is at `0` degrees, so you can simply do `T9 = T4`.

When using the piston timing generation library, the example above [can be optimized easily](https://github.com/dvdvideo1234/E2PistonTiming/blob/master/data/Expression2/converted.txt). To take this a little further, you can also combine the pistons with the opposite top locations like `0` and `180` As `T4 = -T2`, `T5 = -T3`, `T8 = -T1`

[If you need to take this thing further](https://raw.githubusercontent.com/dvdvideo1234/E2PistonTiming/master/data/Expression2/converted_min.txt) please take a look at piston ID tuples `1 > 6`, `4 > 2`, `3 > 5`. Since these tuples are 180 degrees apart, finally you can end up with only 3 timings as `0`, `+120` and `-120`. You can do `T8 = -T1` (As T8 is bind to timing `6`), `T4 = -T2` and `T5 = -T3`.

Congratulations! Now you have a V12 engine with only 3 timings!