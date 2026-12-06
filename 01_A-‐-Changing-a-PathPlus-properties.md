There are two properties that you can change:

**Precision:** it changes how many in-between points are produced in the cache. 

**Closed:** Whether the path closes on itself or its an open line.


***


### SetPrecision
`SetPrecision()`

**Returns:** N/A Can be used in conjunction to other setters

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _prec |  Integer | The desired subdivisions of the path |

The standard precision used by path asset can only exist between 1 and 8. Internally, this number is multiplied some amount, so the resulting path has (for example) more than 8 segments between each point when the precision is 8. PathPlus doesn't have an upper limit on how many subdivisions you can get between points, however it will always be compressed to 8 when the polyline gets baked into a path. Internally, the number provided to the setter function is multiplied by 2, to give a reasonable approximation to the results you get with a "smooth" curve in GameMaker.

> **!** Changing the precision will internally invalidate the cache, but it won't automatically refresh it. You can do so by calling `GenerateCache()`

### SetClosed
`SetClosed()`

**Returns:** N/A Can be used in conjunction to other setters

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _closed | Bool | Whether the path is closed (true) or open (false) |

Changes whether the first and last points are connected or not.

> Changing a path from closed or open to the opposite will **change the path's properties and length**. This will update automatically unless the default configuration is changed, in which case you'll need to call `GenerateProperties()`.