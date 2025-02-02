A PathPlus can be created by simply writing:

`new_path =  new PathPlus()`

However, this will create an **empty** path. You will most likely want to **enhance an already existing path**. To do that simply include the path asset in the arguments, like this:

`new_path =  new PathPlus(PathAsset)`

You can also provide a "polyline", which is an array of coordinates. The coordinates need to be formatted as structs, containing **at least** the variables **x, y and speed**, like this:

`my_line = [{x:0,y:0,speed:100},{x:1,y:1,speed:100}, ... etc ]`

`new_path =  new PathPlus(my_line)`

Providing either one of these elements will generate the counter part. They can both be accessed like this:

`new_path.path`

`new_path.polyline`

If you don't want the counterpart to be generated, you can set the second optional parameter as false, like this:

`new_path =  new PathPlus(PathAsset, false)`

This will keep the polyline array as an empty array.

The path within the PathPlus is a **copy** of the provided path, the original path is **not referenced**.

Additionally a third collection will be created after assigning a new interpolation. This collection is called 'cache' and it contains several interpolated points along the line. When exporting or baking the PathPlus, this is the collection that will be transformed into a path.

***

### Recreating the Polyline

If you modify the **path asset** contained by PathPLus, you will need to regenerate the **polyline**. This is done by calling:

`new_path.PathToPoly()`

PathToPoly() has two optional parameters, `bake_smooth` (false by default) and `keep_speed` (true by default)

`bake_smooth` will bake the curvature of a smooth path by creating points along it. This will not work if the path is linear.

`keep_speed` will keep the speed values for each point present on the path, else it defaults to a speed value of 100.

Regenerating the polyline will make the type reset to `LINEAR`

