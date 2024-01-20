Sets a dash style for line drawing methods.  
All subsequent line drawing methods will use line width set by this method.  The line dash style can be disabled by calling the [G2D.LineDashOff](G2D.LineDashOff).

## Syntax
**G2D.LineDash** _dashWidth&_[, _spaceWidth&_]

## Examples
_Example1_: Draw a dashed circle.
```vb
Import G2D From "lib/graphics/2d.bas"

G2D.LineDash 5
Circle (200, 200), 100, 2
```

## See Also
[G2D.LineCap](G2D.LineCap)  
[G2D.LineWidth](G2D.LineWidth)