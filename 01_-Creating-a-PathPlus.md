### PathPlus
`PathPlus([path],[auto_gen])` _**constructor**_

**Constructor returns:** `PathPlus` struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| [path]        | Path asset or Polyline array  | Path to be used as a base for the PathPlus. If left empty, the Pathplus will be empty|
| [auto_gen]    | Bool          | Whether to generate the counterpart of the path provided or not. (Path generates a polyline, a Polyline generates a path) |


***

A PathPlus can be created by simply writing:

`new_path =  new PathPlus()`

However, this will create an **empty** path. You will most likely want to **enhance an already existing path**. To do that simply include the path asset in the arguments, like this:

`new_path =  new PathPlus(PathAsset)`

You can also provide a "polyline", which is an array of coordinates. The coordinates need to be formatted as structs, containing **at least** the variables **x, y and speed**, like this:

```
my_line = [{x:0,y:0,speed:100},{x:1,y:1,speed:100}, ... etc ]

new_path =  new PathPlus(my_line)
```
The array provided is not verified or formatted by PathPlus, so be sure to format it properly.

Providing either a path or an array will generate the counter part. They can both be accessed like this:

`new_path.path`

`new_path.polyline`

If you don't want the counterpart to be generated, you can set the second optional parameter as false, like this:

`new_path =  new PathPlus(PathAsset, false)`

This will keep the polyline array as an empty array.

The path within the PathPlus is a **copy** of the provided path, the original path is **not referenced**.

Additionally a third collection will be created after assigning a new interpolation. This collection is called 'cache' and it contains several interpolated points along the line. When exporting or baking the PathPlus, this is the collection that will be transformed into a path.

***

### Member Variables

A PathPlus struct will contain the following variables:

| Variable      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| path          | Path Asset    | Holds a GM Path Asset |
| polyline      | Array         | Holds an array containing all the point structs|
| cache         | Array         | Holds an array containing all the point structs and the inbetween interpolated points.|
| precision     | Integer       | The amount of subdivisions between polyline points |
| closed        | Bool          | Whether the path is open or closed |
| type          | Real ( enum ) | Can be PATHPLUS.LINEAR, BEZIER or CATMULL_ROM |
| l             | Integer       | Holds the length of the polyline |
| pixel_length  | Real          | Holds the pixel length of the PathPlus |
| -----------   |||
| _cache_gen    | Bool          | PRIVATE Indicates whether the cache needs to be regenerated. |
| _length_gen   | Bool          | PRIVATE Indicates whether the pixel length needs to be regenerated. |
| _properties   | Struct        | PRIVATE Stores variables necessary for some interpolations |




