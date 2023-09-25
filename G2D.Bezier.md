Draws a bezier curve.

## Syntax
**G2D.Bezier** _sx&_, _sy&_, _cy1&_, _cy1&_, _cy2&_, _cy2&_, _ex&_, _ey&_[, _clr~&_]

## Parameters
* The curve will be drawn between the specified starting position (_sy&_, _sy&_) and the ending position (_ex&_, ey&_).
* The center positions (_cx1&_, _cy1&_) and (_cx2&_, _cy2&_) are used to define the direction and depth of the curve.
* The optional _color~&_ parameter defines the color of the triangle.  If not specified, the default color will be used.

## Examples
_Example1_: Draw a bezier curve between two specified locations on screen.
```vb
Import G2D From "lib/graphics/2d.bas"

Dim As Integer sx, sy, cx1, cy1, cx2, cy2, ex, ey
sx  = 100: sy  = 100
cx1 = 300: cy1 = 50
cx2 = 200: cy2 = 300
ex  = 400: ey  = 300

Circle (sx, sy), 5, 9
Circle (ex, ey), 5, 9
Circle (cx1, cy1), 5, 14
Circle (cx2, cy2), 5, 14
G2D.Bezier sx, sy, cx1, cy1, cx2, cy2, ex, ey, 2
```
## See Also
[G2D.Curve](G2D.Curve)