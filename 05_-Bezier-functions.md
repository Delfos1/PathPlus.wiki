Bezier curves have their own special functions for handling the .. well.. handles.

Handles are defined like the following:

(pointA)--->(h1) .......... (h2)<--(pointB)-->(h1) .......  (h2)<---(pointC)

Handles can be symmetric (both sides have the same length) and continuous (they are diametrically opposed to each-other) or asymmetric and "broken".
"Broken" handles will make a sharp corner.

# Functions

ChangeBezierHandle(_n,x,y,_handle=true,_break = false,_symmetric = false)
> Changes the position of a bezier handle

ChangeRelativeBezierHandle(_n,x,y,_handle=true,_break = false,_symmetric = true)
> Changes the position of a bezier handle to a position relative to its control point

TranslateBezierHandle(_n,x,y,_handle=true,_break = false,_symmetric = true)
> Translates the position of a bezier handle

VectorBezierHandle(_n,_angle,_length,_handle=true,_break = false,_symmetric = true)
> Changes the position of a bezier handle using angle and length from the control point

GetBezierHandleLength(_n,_handle=true)
> Returns the length of a handle

GetBezierHandleAngle(_n,_handle=true)
> Returns the angle of a handle