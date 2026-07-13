Returns an array containing all of the HTML DOM elements which have a given class name.  
_Available in release 0.11.0_

## Syntax
_elements_ = **Dom.GetElementsByClassName** ( _className$_ [,_parentElement_] )

## Parameters
* The _className$_ parameter specifies the class name to match.
* The optional _parentElement_ parameter specifies the DOM element which will be searched.  If not specified, the root document element will be used.

## Examples
### _Example 1_: Print a list of a DOM element's attributes
```qbasic
Import Dom From "lib/web/dom.bas"

Dom.Create "div", , _
    "<div class='menu-bar'>" + _
    "  <div class='menu-item'>File</div>" + _
    "  <div class='menu-item'>Edit</div>" + _
    "  <div class='menu-item'>Help</div>" + _
    "</div>" + _
    "<div class='content'>Page content goes here.</div>"


ReDim elements(0) As Object
elements = Dom.GetElementsByClassName("menu-item")

For i = 1 To UBound(elements)
    Print elements(i).nodeName; ": "; elements(i).innerHTML
Next i
```
### Output
```
DIV: File
DIV: Edit
DIV: Help
```

## See Also
[Dom.Create](Dom.Create)  
[Dom.Get](Dom.Get)  
[JavaScript element.getElementsByClassName()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getElementsByClassName)