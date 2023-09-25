Draws a quadratic curve.

## Syntax
**G2D.Curve** _sx&_, _sy&_, _cy&_, _cy&_, _ex&_, _ey&_[, _clr~&_]

## Parameters
* The curve will be drawn between the specified starting position (_sy&_, _sy&_) and the ending position (_ex&_, ey&_).
* The center position (_cx&_, _cy&_) is used to define the direction and depth of the curve.
* The optional _color~&_ parameter defines the color of the triangle.  If not specified, the default color will be used.

## Examples
_Example1_: Draw a quadratic curve between two specified locations on screen.
```vb
Import G2D From "lib/graphics/2d.bas"

Dim As Integer sx, sy, cx, cy, ex, ey
sx = 100: sy = 100
cx = 250: cy = 50
ex = 200: ey = 200

Circle (sx, sy), 5, 9
Circle (ex, ey), 5, 9
Circle (cx, cy), 5, 14
G2D.Curve sx, sy, cx, cy, ex, ey, 2
```
## See Also
[G2D.Bezier](G2D.Bezier)