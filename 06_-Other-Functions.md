Export()
> Export a .yy file with the contents of the cache polyline. You need to overwrite an existing path in your GameMaker project for it to work.

Reset()
> Empties the cache and the polyline

GenerateCache()
> Generates the cache. Must be invoked after doing any changes to the polyline. Recommended to do it after all the operations. PathPlus keeps track of changes, so it can safely be invoked every step even if there were no changes.

GetPosition(_n)
> Gets the position of any point along the path, from 0 to 1

BakeToPath()
>Transforms all the points in cache into control points of a GM Path. Similar to Export but in runtime.
