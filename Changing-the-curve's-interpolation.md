By default, GMs paths can only be linear or smooth. Smooth is not defined, but its a type of curve called a Quadratic B-Spline. This kind of spline is very smooth, but it doesn't go **through **the control points (the coordinates provided).
With PathPlus you can have two more kinds of curves (or interpolations) that have different results.

***
# Bezier Curves

Bezier curves generate their curvature through the use of additional points often referred to as "handles". This make them very versatile, as you can have all kind of continuities and discontinuities within the same curve. It's the type of curve most often related to vectorial softare.

To set the curve as a Bezier curve, you only need to write:

'new_path.SetBezier()'

This will append handles to every point in the polyline. The handles are called "h1" and "h2" and can be modified with special setter functions.

***
# Catmull-Rom Curves