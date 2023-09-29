Draws a filled circle.

## Syntax
**G2D.FillCircle** _x&_, _y&_, _radius&_[, _clr~&_]

## Parameters
* The circle will be drawn with its center at the position specified by the _x&_ and _y&_ parameters.
* The size of the circle is defined by the _radius&_ parameter.
* The optional _color~&_ parameter defines the color of the triangle.  If not specified, the default color will be used.

## Examples
_Example1_: Draw numerous filled circles of random size at random locations.
```vb
Import G2D From "lib/graphics/2d.bas"

Randomize Timer
For i = 0 to 500
    G2D.FillCircle Rnd * 640, Rnd * 400, Rnd * 40 + 10, Rnd * 14 + 1
    _Limit 200
Next i
```
## See Also
[G2D.Ellipse](G2D.Ellipse)   
[G2D.FillEllipse](G2D.FillEllipse)