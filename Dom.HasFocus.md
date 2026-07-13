Returns true (-1) if the specified element has the input focus, otherwise returns false (0).  
_Available in release 0.11.0_

## Syntax
_result%_ = **Dom.HasFocus** ( _element_ )

## Parameters
* The _element_ parameter specifies the HTML element to test for input focus.

## Example
```qbasic
Import Dom From "lib/web/dom.bas"

Dim Shared As Object panel, txtInput, btnFocus, btnSelectAll

panel = Dom.Create("div")
txtInput = Dom.Create("input", panel)

Print Dom.HasFocus(txtInput)

btnFocus = Dom.Create("button", panel, "Set Focus to Input")
Dom.Event btnFocus, "click", @OnClickFocus
Dom.Event txtInput, "focus", @OnFocus
Dom.Event txtInput, "blur", @OnLoseFocus

Sub OnClickFocus
    Dom.Focus txtInput
End Sub

Sub OnFocus
    Print Dom.HasFocus(txtInput)
End Sub

Sub OnLoseFocus
    Print Dom.HasFocus(txtInput)
End Sub
```

## See Also
[Dom.Create](Dom.Create)  
[Dom.Event](Dom.Event)  
[Dom.Focus](Dom.Focus)  