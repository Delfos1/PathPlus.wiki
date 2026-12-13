To use the results from PathPlus, you will need to use its getters.

### .GetLength
`.GetLength()`

**Returns:**  Real (Pixel length) 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| [_start]        |Integer        | The index of the point to which it will start measuring. _Defaults to 0_   |
| [_end]          |Integer        | The index of the point to which it will stop measuring. _Defaults to the total length of the line_    |

Gets the pixel length of the path. You can provide the `start` and `end` optional arguments to get the length of a specific segment of the polyline or the cache. The pixel length of the path is always stored in the variable `.pixel_length` of the PathPlus. By calling this function you can also regenerate the measurement of the path.

### .GetPointLocation
`.GetGetPointLocation()`

**Returns:** Integer (Point Index)

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|_i | Integer | Index of the point on the polyline |

Gets the relative location of a point index `_i` in the polyline. Returns a normalized position in the path, from 0 to 1.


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

### .GetBbox
`.GetBbox()`

**Returns:** Array [bbox_left,bbox_top,bbox_right,bbox_bottom]

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _padding| Real | Amount of padding to add to the bounding box, in pixels. Default: 0 |
| _from | Real | Position between 0 and 1 representing the extension of the path. Default: 0 |
| _to | Real | Position between 0 and 1 representing the extension of the path. Default: 1 |


Generates a bounding box based on the cached or polyline points. The results are saved in the structs variables `bbox_bottom` `bbox_top` `bbox_left` and  `bbox_right`, and also returned as numbers in an array ordered as `[bbox_left,bbox_top,bbox_right,bbox_bottom]`.