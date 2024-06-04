An empty PathPlus can be created by simply writing:

`new_path =  new PathPlus()`

However, this will create an empty path. You will most likely want to enhance an already existing path. To do that simply include the path asset in the arguments, like this:

`new_path =  new PathPlus(Path)`

You can also provide a "polyline", which is an array of coordinates. The coordinates need to be formatted as structs, containing at least the variables x and y.

Providing either one of these elements will generate the counter part. They can both be accessed like this:

`new_path.path`

`new_path.polyline`

Additionally a third collection will be created after assigning a new interpolation. This collection is called 'cache' and it contains several interpolated points along the line. When exporting the PathPlus, this is the collection that will be transformed into a path.

