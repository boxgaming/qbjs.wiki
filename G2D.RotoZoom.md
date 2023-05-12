Rotates and zooms an image.

## Syntax
**G2D.Rotate** _centerX&_, _centerY&_, _img&_, [_xScale%_], [_yScale%_], [_rotation%_]

## Parameters
* The _centerX&_ and _centerY&_ parameters indicate the location at which the center of the image will be rendered.
* The _img&_ parameter is the id of the image to display.
* The optional _text$_ parameter will set the inner text content of the created element.  For form input elements this will set the element's value attribute.
* The optional _xScale%_ parameter defines the horizontal scale applied to the image.  If not specified, this will default to 1.0.
* The optional _yScale%_ parameter defines the horizontal scale applied to the image.  If not specified, this will default to 1.0. 
* The optional _rotation%_ parameter defines the rotation (in degrees) applied to the image.  If not specified, this will default to 0.

## Examples
_Example1_: Load an image and continuously rotate, alternating between zooming in and zooming out.
```vb
Import G2D From "lib/graphics/2d.bas"

Dim testImg As Long
testImage = _LoadImage("https://raw.githubusercontent.com/boxgaming/qbjs/main/logo.png")

Dim rot, zoom, zf
zf = .05
Do
    Cls
    G2D.RotoZoom 320, 200, testImage, zoom, zoom, rot
    _Limit 60
    rot = rot + 2
    zoom = zoom + zf
    If zoom >=8 Then zf = -.05
    If zoom <=.5 Then zf = .05
    If rot >= 360 Then rot = 0
Loop
```
