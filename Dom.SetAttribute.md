Sets the value of an HTML DOM element's attribute by name.  
_Available in release 0.11.0_

## Syntax
**Dom.SetAttribute** _e_, _attributeName_, _attributeValue_

## Parameters
* The _e_ parameter specifies the DOM element on which the operation will be applied.
* The _attributeName_ parameter specifies the name of the attribute which will be set.
* The _attributeName_ parameter specifies the new value for the attribute.

## Examples
### _Example 1_: Set DOM element attribute values
```qbasic
Import Dom From "lib/web/dom.bas"

Dim As Object div, img
div = Dom.Create("div")
div.innerHTML = "<img id='test-image' src='logo.png' height='300' width='400' data-payload='test data'>"

img = Dom.Get("test-image")

Dim As Object attr
Dom.SetAttribute img, "height", "350"
Dom.SetAttribute img, "data-payload", "new data value"

Print Dom.GetAttribute(img, "data-payload")
```
### Output
```
new data value
```

## See Also
[Dom.GetAttribute](Dom.GetAttribute)  
[Dom.GetAttributeNames](Dom.GetAttributeNames)  
[JavaScript element.setAttribute()](https://developer.mozilla.org/en-US/docs/Web/API/Element/setAttribute)