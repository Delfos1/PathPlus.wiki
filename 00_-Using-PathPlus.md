The basic steps for using PathPlus are the same as when using paths.

1. Create a path: This can be either an empty path or based on an existing path, either an asset or a generated path through a function.
2. Modify the path: Add, change, or remove points. Change the PathPlus' interpolation to get new kinds of curves.
3. Export or use the path: The PathPlus can be baked into a GMPath, exported as a .yy file or used as-is.

# PathPlus Getters

To use the results from PathPlus, you will need to use its getters.

`GetLength()`

Optional Arguments: _start The index of the point to which it will start measuring

_end   The index of the point to which it will stop measuring

Returns: Real (pixel length)

`GetClosestPoint()`

Argument: _n Position between 0 and 1 representing the extension of the path

Returns: Real (Point Index)

Gets the closest control point on the path. Returns an index from the polyline array

`GetClosestToCoord()`

Arguments: _x Position x on room space

 	   _y Position y on room space

 Optional Arguments:  _point_or_length Whether to return a point index (true - default ) or a normalized length (false)

 	             _use_cache Whether to use the cache (true) or the polyline (false - default)

`Sample()`

 Argument: _n Position between 0 and 1 representing the extension of the path

`SampleFromCache()`

 Argument: _n Position between 0 and 1 representing the extension of the path