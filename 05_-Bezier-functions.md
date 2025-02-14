Bezier curves have their own special functions for _handling_ the ... well... _**handles**_ .

Handles are defined like the following:


> (pointA)--->[A.h1] ----- [B.h2]<--(pointB)-->[B.h1] ------  [C.h2]<---(pointC)

> h1 and h2 are the names of the handles, represented between brackets.

Handles can be symmetric (both sides have the same length) and continuous (they are diametrically opposed to each-other) or asymmetric and "broken".
"Broken" handles will make a sharp corner.

# Functions

## Setters

### .ChangeBezierHandle
`.ChangeBezierHandle()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n        |Integer        | The index of the point to which the Bezier handle belongs.   |
| x        |Real        | New room space coordinate for the handle   |
| y        |Real        | New room space coordinate for the handle   |
| [_handle]     |Bool | determines which of the two handles are being changed, either with the flow (towards the next point, `True`) or against the flow (towards the previous point, `False`) _Defaults to True_   |
| [_break]      |Bool | If true, the other handle will not change. Otherwise, it changes its position so its angle is diametrically opposed. _Defaults to False_   |
| [_symmetric]  |Bool | Determines if the other handle will change its length to be equal to the handle being changed (true) or not (false). _Defaults to True_   |


Changes the position of a bezier handle to a new position. The optional arguments determine which of the two handles are picked and whether or not the other handle is changed too.


### .ChangeRelativeBezierHandle
`.ChangeRelativeBezierHandle()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n        |Integer        | The index of the point to which the Bezier handle belongs.   |
| x        |Real        | New coordinate relative to the point to which the handle belongs.   |
| y        |Real        | New coordinate relative to the point to which the handle belongs.   |
| [_handle]     |Bool | determines which of the two handles are being changed, either with the flow (towards the next point, `True`) or against the flow (towards the previous point, `False`) _Defaults to True_   |
| [_break]      |Bool | If true, the other handle will not change. Otherwise, it changes its position so its angle is diametrically opposed. _Defaults to False_   |
| [_symmetric]  |Bool | Determines if the other handle will change its length to be equal to the handle being changed (true) or not (false). _Defaults to True_   |


Changes the position of a bezier handle to a position **relative to its control point**. The optional arguments determine which of the two handles are picked and whether or not the other handle is changed too.


### .TranslateBezierHandle
`.TranslateBezierHandle()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n        |Integer        | The index of the point to which the Bezier handle belongs.   |
| x        |Real        | New coordinate relative to its current position.   |
| y        |Real        | New coordinate relative to its current position.   |
| [_handle]     |Bool | determines which of the two handles are being changed, either with the flow (towards the next point, `True`) or against the flow (towards the previous point, `False`) _Defaults to True_   |
| [_break]      |Bool | If true, the other handle will not change. Otherwise, it changes its position so its angle is diametrically opposed. _Defaults to False_   |
| [_symmetric]  |Bool | Determines if the other handle will change its length to be equal to the handle being changed (true) or not (false). _Defaults to True_   |

Translates the position of a bezier handle


### .VectorBezierHandle
`.VectorBezierHandle()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n        |Integer        | The index of the point to which the Bezier handle belongs.   |
| angle      |Real        | New angle of the handle.   |
| length       |Real        | New length of the handle.   |
| [_handle]     |Bool | determines which of the two handles are being changed, either with the flow (towards the next point, `True`) or against the flow (towards the previous point, `False`) _Defaults to True_   |
| [_break]      |Bool | If true, the other handle will not change. Otherwise, it changes its position so its angle is diametrically opposed. _Defaults to False_   |
| [_symmetric]  |Bool | Determines if the other handle will change its length to be equal to the handle being changed (true) or not (false). _Defaults to True_   |

Changes the position of a bezier handle using angle and length.

## Getters

### .GetBezierHandleLength
`.GetBezierHandleLength()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n        |Integer        | The index of the point to which the Bezier handle belongs.   |
| [_handle]     |Bool | Determines which of the two handles are being retrieved, either with the flow (towards the next point, `True`) or against the flow (towards the previous point, `False`) _Defaults to True_   |

**Returns :** Length of a handle from the control point (Real).


### .GetBezierHandleAngle
`.GetBezierHandleAngle()`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| n        |Integer        | The index of the point to which the Bezier handle belongs.   |
| [_handle]     |Bool | Determines which of the two handles are being retrieved, either with the flow (towards the next point, `True`) or against the flow (towards the previous point, `False`) _Defaults to True_   |

**Returns :** Angle of a handle from the control point (Real).
