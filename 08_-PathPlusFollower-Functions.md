### .SetSpeed
`.SetSpeed()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| min | Real | Sets the minimum speed for when the Path's speed is 0 |
| max | Real | Sets the maximum speed for when the Path's speed is 100 |

### .SetPosition
`.SetPosition()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n | Real Between 0 and 1| Position along the path, 0 representing the start and 1 the end (in a closed path, 1 is also the first point) |

Positions the Follower in the n point on the Path. Setting a position will update `x`, `y` , `normal` and `transversal` .


### .SetDirection
`.SetDirection()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|[dir]| Real (Enum) | Direction of the follower. Can be PP_FOLLOW.FORWARD or PP_FOLLOW.BACKWARD. It is FORWARD by default |

Changes the direction the follower will be moving if it performs a StepForward. Forward is a direction from 0 to 1, and Backward is the opposite.

### .SetActionOnEnd
`.SetActionOnEnd()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|[action] | Real (Enum) | Can be PP_FOLLOW.STOP, PP_FOLLOW.CONTINUE , PP_FOLLOW.CYCLE or PP_FOLLOW.BOUNCE. It is BOUNCE by default |

Determines what happens when the follower gets to the end of the path. What counts as the end will depend on the direction of the follower.
The actions are the same as GM's Path actions and they are : 

*  PP_FOLLOW.STOP

   Follower will stop at this point and wont move anymore.

*  PP_FOLLOW.CONTINUE

   Follower will change its relative position to "continue" the path from where it ended. It doesn't currently work with BACKWARD travelling followers.

*  PP_FOLLOW.CYCLE

   Follower will return to the beginning of the path when it reaches an extreme (0 if its going FORWARD and 1 if its going BACKWARDS).

*  PP_FOLLOW.BOUNCE
  
   Follower will change direction when it reaches an extreme.


### .StepForward
`.StepForward()`

Returns: point struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| [step_length ]| Real          | Changes the sampling resolution or step size. Default is 1|
| cache         | Bool          | Whether to sample the cache or the pure path. Default is TRUE |

StepForward will sample the **next** position on the path. It takes into consideration the minimum and maximum speeds, and the current speed of the path.
It updates `x`, `y`, `curr_speed` , `location_on_path`, `normal and transversal`. It also returns all the contents of the point sampled, including any user variables if there were any.
Step size can be altered by changing the `step_length` argument.
By default the PathPlus will be sampled at the cache, this can be changed by setting the `cache` argument to `false` .

### .StepBackward
`.StepBackward()`

**Returns:** point struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| [step_length ]| Real          | Changes the sampling resolution or step size. Default is 1|
| cache         | Bool          | Whether to sample the cache or the pure path. Default is TRUE |

StepForward will sample the **previous** position on the path . It takes into consideration the minimum and maximum speeds, and the current speed of the path. Previous is relative to the current direction of the follower.
It updates `x`, `y`, `curr_speed` , `location_on_path`, `normal and transversal`. It also returns all the contents of the point sampled, including any user variables if there were any.
Step size can be altered by changing the `step_length` argument.
By default the PathPlus will be sampled at the cache, this can be changed by setting the `cache` argument to `false` .

### .GenerateACurve
`GenerateACurve`

**Returns:** animation curve

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|curve_name     | String        | Name of the curve  |
| cache         | Bool          | Whether to sample the cache or the pure path. Default is TRUE |

It generates an animation curve based on the current parameters of the follower. The speed turns effectively into a sampling frequency parameter.
The generated curve contains the channels `x`, `y` , `normal` and `transversal` .
