Draws a filled rectangle with rounded corners.

## Syntax
**G2D.FillRoundRect** _x&_, _y&_, _width&_, _height&_, _radius_[, _clr~&_]

## Parameters
* The rectangle will be drawn with its top left corner at the position specified by the _x&_ and _y&_ parameters.
* The size of the rectangle is defined by the _width&_ and _height&_ parameters.
* The _radius&_ parameter the amount to which the corners will be rounded.
* The optional _color~&_ parameter defines the color of the triangle.  If not specified, the default color will be used.

## Examples
_Example1_: Draw numerous filled, rounded rectangles of random size at random locations.
```vb
Import G2D From "lib/graphics/2d.bas"

Randomize Timer
For i = 0 to 500
    G2D.FillRoundRect Rnd * 640, Rnd * 400, Rnd * 200 + 10, Rnd * 200 + 10, Rnd * 40, Rnd * 14 + 1
    _Limit 200
Next i
```
## See Also
[G2D.RoundRect](G2D.RoundRect)