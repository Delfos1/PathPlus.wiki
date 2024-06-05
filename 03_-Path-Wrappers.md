PathPlus includes all the path functions in a wrapper form for your convenience. These will alter the path contained within your PathPlus struct.
Changing your path will make your polyline and path mismatch, and you should invoke `PathToPoly()` right after.

# Function List

**PathAddPoint**(x,y,speed=100)

**PathChangePoint**(n,x,y,speed=100)

**PathInsertPoint**(n,x,y,speed=100)

**PathDeletePoint**(n)

**PathFlip**(bool)

> PathFlip includes both path_flip (false) and path_mirror (true)

**PathScale**(xscale,yscale)

**PathRotate**(angle)

**PathTranslate**(x,y)

**PathReverse**()

**PathSet**(_path)

**PathAppend**(_path)
