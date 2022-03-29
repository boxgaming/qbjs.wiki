Creates a new html element and adds it to the current page.

The function version of this keyword will return an object reference to the DOM element which can be further manipulated or passed in as input to subsequent DOM operations.

## Syntax
_domElement_ = **DomCreate** (_elementName$_ _[, parent]_ _[, text$]_ _[,elementId$]_ _[, insertBefore]_)  
  
**DomCreate** _elementName$_ _[, parent]_ _[, text$]_ _[,elementId$]_ _[, insertBefore]_

## Parameters
* The _elementName$_ parameter indicates the type of html element to be created (i.e. "div", "input", "button").
* The option _parent_ parameter can be either the object returned from a previous [[DomCreate]] method or [[DomGet]] method or the String id of the parent element.  The created element will be appended to the end of the current contents of the parent element (unless the _insertBefore_ parameter is specified).
* The optional _text$_ parameter will set the inner text content of the created element.  For form input elements this will set the element's value attribute.
* The optional _elementId$_ parameter will set the id attribute of the created element.  This id can be referenced by subsequent DOM methods.
* The optional _insertBefore_ parameter can be either the object returned from a previous [[DomCreate]] or [[DomGet]] method or the String id of a sibling html element.  The newly created element will be inserted into the specified _parent_ container element immediately before the indicated _insertBefore_ element.

## Examples
_Example1_: Create a new html BUTTON element inside a DIV panel which will be placed beneath the screen canvas.
```vb
Dim panel, btn
panel = DomCreate("div")
btn = DomCreate("button", panel, "Push Me")
```

## See Also
[[DomAdd]]
[[DomContainer]]
[[DomCreate]]
[[DomEvent]]
[[DomGet]]
[[DomGetImage]]
[[DomRemove]]