For both Bezier and Catmull-Rom polylines there are a few functions to modify the polyline, just as the paths have.
Besides the x and y, you can supply any other amount of variables within a struct as the third argument, like this:

`new_path.AddPoint(280,200,{speed:100 , another_var: 80 , string: "thats right"})`

PathPlus will only use variables x,y, and speed. However you can use the other variables for your own systems.

# Function List

**AddPoint**
>  Adds point to the Polyline

**InsertPoint**
> Inserts a point to the polyline at the n position

**RemovePoint**
> Removes the point on the polyline at the n position

**ChangePoint**
> Changes the point on the polyline at the n position

**TranslatePoint**
> Translates the n point on the polyline relative to its current position

**ChangePointVariable**
> Changes a single variable within a point. To be used with user made variables. For PathPlus variables use the proper getters