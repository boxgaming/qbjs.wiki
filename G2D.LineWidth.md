Gets or sets the current line width.  
All subsequent drawing methods will use line width set by this method.

## Syntax
_lineWidth_ = **G2D.LineWidth**  
**G2D.LineWidth** _lineWidth&_

## Examples
_Example1_: Draw a thick circle.
```vb
Import G2D From "lib/graphics/2d.bas"

Dim oldWidth As Long
oldWidth = G2D.LineWidth

G2D.LineWidth 10
Circle (200, 200), 100, 2
```

## See Also
[G2D.LineCap](G2D.LineCap)  
[G2D.LineDash](G2D.LineDash)