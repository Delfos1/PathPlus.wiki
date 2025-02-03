By default, GMs paths can only be linear or smooth. _Smooth_ is not defined, but its a type of curve called a _Quadratic B-Spline_. This kind of spline is very smooth, but it doesn't go **through** the control points (the coordinates provided).
With PathPlus you can have two more kinds of curves (or interpolations) that have different results.

***
# Bezier Curves

Bezier curves generate their curvature through the use of additional points often referred to as "handles". This make them very versatile, as you can have all kind of continuities and discontinuities within the same curve. It's the type of curve most often related to vectorial software.

To set the curve as a Bezier curve, you only need to write:

`new_path.SetBezier()`

This will append handles to every point in the polyline. The handles are called `h1` and `h2` and can be modified with special setter functions.

***
# Catmull-Rom Curves

Catmull-Rom curves generate their curvature out of 2 parameters: `alpha` and `tension` . Tension will, essentially, lerp between a linear interpolation and the curve interpolation, from 0 being completely curved and 1 being linear. Alpha on the other hand changes the "style" of the curve. 0 tends to overshoot or generate loops when the control points are close together, while 1 is very "tight". 0.5 is called the "centripetal" Catmull-Rom curve. If you are a math-y person, this will make more sense to you than it makes to me. Otherwise, I recommend trying it out to see what you like more.
The default values are 0.5 for alpha and 0 for tension, as these are the most "pleasing" and the most likely to be used.

``new_path.SetCatmullRom(_alpha,_tension)``

Setting a Catmull-Rom curve will not append any extra variables to the points, but it will add the variables "alpha" and "tension" to the private struct _properties . If you wish to change those values, just recall the SetCatmullRom function.

# Recreating the Polyline

If you modify the **path asset** contained by PathPLus, you will need to regenerate the **polyline**. This is done by calling:

`new_path.PathToPoly()`

PathToPoly() has two optional parameters, `bake_smooth` (false by default) and `keep_speed` (true by default)

`bake_smooth` will bake the curvature of a smooth path by creating points along it. This will not work if the path is linear.

`keep_speed` will keep the speed values for each point present on the path, else it defaults to a speed value of 100.

Regenerating the polyline will make the type reset to `LINEAR`


