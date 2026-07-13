Selects all text in a specified input or textarea element.  
_Available in release 0.11.0_

## Syntax
**Dom.SelectAll** _element_

## Parameters
* The _element_ parameter specifies the HTML element that should receive the operation.

## Example
```qbasic
Import Dom From "lib/web/dom.bas"

Dim Shared As Object panel, txtInput, btnSelectAll

panel = Dom.Create("div")
txtInput = Dom.Create("input", panel)
btnSelectAll = Dom.Create("button", panel, "Select All Text")
Dom.Event btnSelectAll, "click", @OnSelectAll

Sub OnSelectAll
    Dom.SelectAll txtInput
End Sub
```

## See Also
[Dom.Create](Dom.Create)  
[Dom.Focus](Dom.Focus)  
[JavaScript HTMLInputElement: select()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/select)  
[JavaScript HTMLTextAreaElement: select()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLTextAreaElement/select)