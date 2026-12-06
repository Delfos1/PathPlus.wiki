### .Export
`.Export(file)`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|[file] | String | Address and file name for saving the resource |

Export a .pp (pathplus) file containing all of the pathplus properties. If left empty, it will prompt a save file dialogue.

### .ExportToYY
`.ExportToYY()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|None |  |  |

Export a .yy file with the contents of the cache polyline. You need to overwrite an existing path in your GameMaker project for it to work.

### .Reset
`.Reset()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|None |  |  |

Empties the cache, the polyline and the path. Resets all properties.

### .GenerateProperties
`.GenerateProperties()`
| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|None |  |  |

Generates length, normal, transversal, and curve properties for the path. Only use if you have deactivated the automatic regeneration from the Config file

### .GenerateCache
`.GenerateCache()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|[_precision]   | Integer       | Use a different precision than the one stored by the PathPlus  |
|[_force]       | Bool          | Remake the cache regardless of the flag `_gen_cache`. *Default: False* |

Generates the cache. PathPlus keeps track of changes, so it can safely be invoked every step even if there were no changes. It is usually invoked by default by any operations that require the cache, however this can be disabled in the configuration.

### .GenerateCacheEven
`.GenerateCacheEven()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|[_pxlenght]   | Real       | The length in pixels to be used as a sampling distance  |

Generates a cache disregarding the polyline points and sampling the path at even intervals. The resulting points might be closer or further away than intended as the sampling can literally "cut corners" and make the length of the path shorter or longer depending on the sampling length. Shorter sampling lengths will provide better definition. This function requires generating a cache previously, as it samples from the cache.

### .BakeToPath
`.BakeToPath()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|None |  |  |

Transforms all the points in cache into control points of a GM Path. Similar to Export but in runtime.

### .DebugDraw
`.DebugDraw()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| [x]           | Real          | Relative x coordinate. *Default: 0* |
| [y]           | Real          | Relative y coordinate. *Default: 0* |
| [_points]     | Bool          | Draw Points. *Default: False* |
| [_path]       | Bool          | Draw Path Asset instead of Polyline or Cache. *Default: False* |
| [_force_poly] | Bool          | Override cache and show polyline only. *Default: False* |

Draws the Polyline or the Cache. It chooses between them depending on the type of path ( uses cache for Bezier or Catmull-Rom). 
The colors and some sizes used can be changed from the configuration file.
Other things that can be activated from the config file are:

* Show Normals
* Show Point number
* Show Point Speed

All of these get activated by showing `_points`.

### .AddNoise
`.AddNoise()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|amp | Real | The maximum amplitud of the noise |
|[freq]| Real | The frequency of the noise, counted as every how many points the noise gets distributed. _Default: 1_ |

This function adds random noise to the cache, using the default GM random functions. A frequency of 1 will apply noise to every single point, a frequency of 2 will apply noise every other point, lerping between them, and so on. The amplitud of the noise is applied on the normal axis of the point.
The cache can be recreated to eliminate the noise, as the noise doesn't affect the polyline.

### .Simplify
`.Simplify()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|[e] | Real | Number between 0 and 1 (representing 0 and the max distance between points on the path). 0 = no change, 1 = removes all but 2 points.  |


Removes redundant points with the Ramer-Douglas-Pecker algorithm . By default, it tries to find a measured number that will work for most cases.