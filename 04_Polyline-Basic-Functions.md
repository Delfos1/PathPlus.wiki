For both Bezier and Catmull-Rom polylines there are a few functions to modify the polyline, just as the paths have.
Besides the x and y, you can supply any other amount of variables within a struct as the third argument, like this:

`new_path.AddPoint(280,200,{speed:100 , another_var: 80 , string: "thats right"})`

PathPlus will only use variables x,y, and speed. However you can use the other variables for your own systems.

# Function List

### .AddPoint
`.AddPoint()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| x  | Real | X coordinate of the new point |
| y  | Real | Y coordinate of the new point |
| [speed] | Real | Speed percentual value of the new point. *Default value is 100* |
| [optional_vars] | Struct | User defined variables to be appended to the point. |

Creates a new point at the end of the polyline.

### .InsertPoint
`.InsertPoint()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n | Integer | Index where the point will be inserted |
| x  | Real | X coordinate of the new point |
| y  | Real | Y coordinate of the new point |
| [speed] | Real | Speed percentual value of the new point. *Default value is 100* |
| [optional_vars] | Struct | User defined variables to be appended to the point. |

Inserts a new point to the polyline at the n index.

### .RemovePoint
`.RemovePoint()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n | Integer | Index of the point(s) to be removed |
| amount | Integer | Amount of points to remove starting from the index |

Removes the point or points on the polyline at the n position

### .ChangePoint
`.ChangePoint()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n | Integer | Index of the point to change |
| x  | Real | New X coordinate for the point n |
| y  | Real | New Y coordinate for the point n |
| [speed] | Real | New speed percentual value for the point n. *By default the speed remains unchanged* |

> Changes the point on the polyline at the n position

### .TranslatePoint
`.TranslatePoint()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n | Integer | Index of the point to change |
| x  | Real | Relative change on the X coordinate for the point n |
| y  | Real | Relative change on the Y coordinate for the point n |

Translates the n point on the polyline relative to its current position

### .ChangePointVariable
`.ChangePointVariable()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n | Integer | Index of the point to change |
| var_as_string | String| Name of the custom variable to change |
| new_value | Any | New value for the user defined variable |

Changes a single variable within a point. To be used with user made variables. For PathPlus variables use the proper setters