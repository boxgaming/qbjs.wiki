Draws a filled triangle.

## Syntax
**G2D.FillTriangle** _x1&_, _y1&_, _x2&_, _y2&_, _x3&_, _y3&_ [, _clr~&_]

## Parameters
* The three sets of x and y parameters define the three points of the triangle to render.
* The optional _color~&_ parameter defines the color of the triangle.  If not specified, the default color will be used.

## Examples
_Example1_: Draw numerous filled triangles of random size at random locations.
```vb
Import GFX From "lib/graphics/2d.bas"

Randomize Timer
Dim i As Integer
For i = 1 To 500
    GFX.FillTriangle Rnd * 640, Rnd * 400, Rnd * 640, Rnd * 480, Rnd * 640, Rnd * 480, Rnd * 14 + 1
    _Limit 200
Next i
```
## See Also
[G2D.Triangle](G2D.Triangle)