Sets the input focus to a specified element.  
_Available in release 0.11.0_

## Syntax
**Dom.Focus** _element_

## Parameters
* The _element_ parameter specifies the HTML element that should receive the input focus.

## Example
```qbasic
Import Dom From "lib/web/dom.bas"

Dim Shared As Object panel, txtInput, btnFocus

panel = Dom.Create("div")
txtInput = Dom.Create("input", panel)
btnFocus = Dom.Create("button", panel, "Set Focus to Input")
Dom.Event btnFocus, "click", @OnClickFocus

Sub OnClickFocus
    Dom.Focus txtInput
End Sub
```

## See Also
[Dom.Create](Dom.Create)  
[Dom.SelectAll](Dom.SelectAll)  
[JavaScript HTMLElement: focus()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus)