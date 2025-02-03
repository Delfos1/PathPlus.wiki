The basic steps for using PathPlus are the same as when using paths.

1. Create a path: This can be either an empty path or based on an existing path, either an asset or a generated path through a function.
2. Modify the path: Add, change, or remove points. Change the PathPlus' interpolation to get new kinds of curves.
3. Export or use the path: The PathPlus can be baked into a GMPath, exported as a .yy file or used as-is.

# PathPlus Getters

To use the results from PathPlus, you will need to use its getters.

### .GetLength
`.GetLength()`

**Returns:**  Real (Pixel length) 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| [_start]        |Integer        | The index of the point to which it will start measuring. _Defaults to 0_   |
| [_end]          |Integer        | The index of the point to which it will stop measuring. _Defaults to the total length of the line_    |

Gets the pixel length of the path. You can provide the `start` and `end` optional arguments to get the length of a specific segment of the polyline or the cache. The pixel length of the path is always stored in the variable `.pixel_length` of the PathPlus. By calling this function you can also regenerate the measurement of the path.

### .GetClosestPoint
`.GetClosestPoint()`

**Returns:** Integer (Point Index)

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|_n | Real |Position between 0 and 1 representing the extension of the path |

Gets the closest point on the path. Returns an index from the polyline array.

### .GetClosestToCoord
`.GetClosestToCoord()`

**Returns:** Real (Point Index) or Real ( Normalized length of the path from 0 to 1 )

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _x| Real | Position x on room space |
|_y | Real | Position y on room space |
| [_point_or_length] | Bool  | Whether to return a point index (true - default ) or a normalized length (false) |
| [_use_cache] |  Bool   | Whether to use the cache (true) or the polyline (false - default) |

Finds the closest point on the path to a room coordinate. It assumes the path has absolute coordinates. It can return an index for a point (either from the polyline or the cache) or a normalized length (from 0 to 1).

### .Sample
`.Sample()`

**Returns:** Struct ( The state of the path at the sampled point. Includes variables x, y, speed, normal, transversal )

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _n | Real | Position between 0 and 1 representing the extension of the path |

Samples the path at the point *n* , between 0 and 1. It's more precise than sampling from the cache but slower.

### .SampleFromCache
`.SampleFromCache()`

**Returns:** Struct ( The state of the path at the sampled point. Includes variables x, y, speed, normal, transversal )

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _n | Real | Position between 0 and 1 representing the extension of the path |

Samples the path at the point *n* , between 0 and 1. It's less precise than sampling from the pure path but faster. 
If the path has been modified and the cache is not updated, it will update the cache before retrieving the sample unless that option is turned off in the configuration.