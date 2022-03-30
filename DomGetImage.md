Returns the html canvas element associated with a QB image.

This would include images created with a QB64 image keyword (i.e. _NewImage, _CopyImage) as well as the main screen image (0).

## Syntax
_domElement_ = **DomGetImage** (_imageId$_)  

## Parameters
* The _imageId$_ parameter indicates the id of the QB image.  The main screen canvas can be retrieved by passing a 0 in as the value for this parameter.


## See Also
[[DomAdd]]
[[DomContainer]]
[[DomCreate]]
[[DomEvent]]
[[DomGet]]
[[DomGetImage]]
[[DomRemove]]