Returns the value of an HTML DOM element's attribute by name.  
_Available in release 0.11.0_

## Syntax
_result_ = **Dom.GetAttribute** ( _e_, _attributeName_ )

## Parameters
* The _e_ parameter specifies the DOM element on which the operation will be applied.
* The _attributeName_ parameter specifies the name of the attribute which will be retrieved.

## Examples
### _Example 1_: Retrieve DOM element attribute values
```qbasic
Import Dom From "lib/web/dom.bas"

Dim As Object div, img
div = Dom.Create("div")
div.innerHTML = "<img id='test-image' src='logo.png' height='300' width='400' data-payload='test data'>"

img = Dom.Get("test-image")

Dim As Object attr
attr = Dom.GetAttribute(img, "width")
Print attr

attr = Dom.GetAttribute(img, "data-payload")
Print attr
```
### Output
```
400
test data
```

## See Also
[Dom.GetAttributeNames](Dom.GetAttributeNames)  
[Dom.SetAttribute](Dom.SetAttribute)  
[JavaScript element.getAttribute()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttribute)