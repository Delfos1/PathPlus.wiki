### PathPlusFollower
`PathPlusFollower(pathplus,[relative])` _**constructor**_

**Constructor returns:** `PathPlusFollower` struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| pathplus        | Path asset or Polyline array  | PathPlus that the instance will be following|
| [xrelative]    | Real          | Sets the path relative to this x coordinate or leave empty to use the path's absolute values. |
| [yrelative]    | Real          | Sets the path relative to this x coordinate or leave empty to use the path's absolute values. |


***

A **PathPlusFollower** lets you use the Polyline and Cache in a PathPlus in the same way you can use a normal GM Path asset, by assigning the path to an instance. In the case of PathPlus all operations are contained within the PathPlusFollower struct, so you can manipulate several objects within an instance, use paths on assets that wouldn't normally accept paths, etc.

To create a new Follower simply write:

`new_follower =  new PathPlusFollower(path_plus)`

Then the `Step Event` could look something like this:

```
new_follower .StepForward()
x = new_follower.x
y = new_follower.y
image_angle = new_follower.transversal
```

This would update the instance to the `new_follower`'s `x` and `y` coordinates and the `new_follower`'s `transversal` angle.

***

### Member Variables

A `PathPlusFollower` struct will contain the following variables:

| Variable      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| path          | Path Plus struct   | Holds a reference to a PathPlus struct |
| x             | Real          | Current x position of the follower. |
| y             | Real          | Current y position of the follower. |
| x_start       | Real          | X coordinate used if the path is relative to the instance |
| y_start       | Real          | Y coordinate used if the path is relative to the instance |
| direction     | Real ( enum ) | Can be PP_FOLLOW.FORWARD (1) or PP_FOLLOW.BACKWARD (-1) |
| on_end        | Real ( enum ) | Can be PP_FOLLOW.STOP, PP_FOLLOW.CONTINUE , PP_FOLLOW.CYCLE or PP_FOLLOW.BOUNCE |
| location_on_path  | Real      | Holds the current location of the follower on the PathPlus, normalised to a number between 0 and 1 |
| curr_speed    | Real          | Current relative speed of the path |
| speed         | Real          | Max speed to which the instance will be moving if the path speed is 100. By Default it is 10 |
| min_speed     | Real          | Min speed to which the instance will be moving if the path speed is 0. By Default it is 1|
| normal        | Angle         | Normal angle of the current point on the path |
| transversal   | Angle         | Transversal angle of the current point on the path, pointing towards where the follower is headed |


