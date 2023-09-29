Draws an ellipse.

## Syntax
**G2D.Ellipse** _x&_, _y&_, _radiusX&_, _radiusY&_ [, _rotation&_ [, _clr~&_]

## Parameters
* The ellipse will be drawn with its center at the position specified by the _x&_ and _y&_ parameters.
* The size of the ellipse is defined by the _radiusX&_ and _radiusY&_ parameters.
* The optional _rotation&_ parameter defines the rotation of the ellipse in degrees.  If not specified, this value defaults to 0.
* The optional _color~&_ parameter defines the color of the triangle.  If not specified, the default color will be used.

## Examples
_Example1_: Draw numerous llipses of random size at random locations and angles of rotation.
```vb
Import G2D From "lib/graphics/2d.bas"

Randomize Timer
For i = 0 to 500
    G2D.Ellipse Rnd * 640, Rnd * 400, Rnd * 40 + 10, Rnd * 40 + 10, Rnd * 360, Rnd * 14 + 1
    _Limit 200
Next i
```
## See Also
[G2D.FillEllipse](G2D.FillEllipse)  
[G2D.FillCircle](G2D.FillCircle)