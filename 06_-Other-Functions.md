### .Export
`.Export()`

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
|[_even_distribution]   | Bool  | Sample the inbetween points at approximately the same pixel distance. *Default: False* |
|[_force]       | Bool          | Remake the cache regardless of the flag `_gen_cache`. *Default: False* |

Generates the cache. PathPlus keeps track of changes, so it can safely be invoked every step even if there were no changes. It is usually invoked by default by any operations that require the cache, however this can be disabled in the configuration.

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