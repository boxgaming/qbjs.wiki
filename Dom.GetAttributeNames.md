Returns an array containing the names of all of a specified HTML DOM element's attributes.  
_Available in release 0.11.0_

## Syntax
_names_ = **Dom.GetAttributeNames** ( _e_ )

## Parameters
* The _e_ parameter specifies the DOM element on which the operation will be applied.

## Examples
### _Example 1_: Print a list of a DOM element's attributes
```qbasic
Import Dom From "lib/web/dom.bas"

Dim As Object div, img
div = Dom.Create("div")
div.innerHTML = "<img id='test-image' src='logo.png' height='300' width='400' data-payload='test data'>"

img = Dom.Get("test-image")

ReDim anames(0) As String
anames = Dom.GetAttributeNames("test-image")

For i = 1 To UBound(anames)
    Print anames(i); " = "; Dom.GetAttribute(img, anames(i))
Next i
```
### Output
```
id = test-image
src = logo.png
height = 300
width = 400
data-payload = test data
```

## See Also
[Dom.GetAttribute](Dom.GetAttribute)  
[Dom.SetAttribute](Dom.SetAttribute)  
[JavaScript element.getAttributeNames()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttributeNames)