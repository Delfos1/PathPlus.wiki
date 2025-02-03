PathPlus includes all the path functions in a wrapper form for your convenience. These will alter the path contained within your PathPlus struct.
Changing your path will make your polyline and path mismatch, and you should invoke `PathToPoly()` right after.
They can be used in conjunction with other setters, like this:

`new_path.PathAddPoint(10,5).PathAddPoint(30,45).PathInsertPoint(1,20,30)`

# Function List

### .PathAddPoint
`.PathAddPoint()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| x  | Real | X coordinate of the new point |
| y  | Real | Y coordinate of the new point |
| [speed] | Real | Speed percentual value of the new point. *Default value is 100* |


### .PathChangePoint 
`.PathChangePoint()` 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n | Integer | Index of the point to change |
| x  | Real | New X coordinate for the point n |
| y  | Real | New Y coordinate for the point n |
| [speed] | Real | New speed percentual value for the point n. *Default value is 100* |


### .PathInsertPoint
`.PathInsertPoint()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n | Integer | Index where the point will be inserted |
| x  | Real | X coordinate of the new point |
| y  | Real | Y coordinate of the new point |
| [speed] | Real | Speed percentual value of the new point. *Default value is 100* |


### .PathDeletePoint
`.PathDeletePoint()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n | Integer | Index of the point to delete |

### .PathFlip
`.PathFlip()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| bool | Bool | path_flip (false) and path_mirror (true) | 

PathFlip includes both path_flip (false) , which flips the path vertically, and path_mirror (true) , which flips it horizontally.

### .PathScale
`.PathScale()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| xscale | Real | Scale for the x axis | 
| yscale | Real | Scale for the y axis | 

### .PathRotate
`.PathRotate()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| angle | Real | New angle for the path | 

### .PathTranslate
`.PathTranslate()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| x | Real | Relative translation on x of the path compared to its current position | 
| y | Real | Relative translation on y of the path compared to its current position | 

### .PathReverse
`.PathReverse()`

Reverses the path flow, making the first point the last and viceversa.

### .PathSet
`.PathSet()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _path | Path Asset | Path asset to be replace the current path |

### .PathAppend
`.PathAppend()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _path | Path Asset | Path asset to be appended at the end of the current path. |