Prevents further propagation of the current event in the capturing and bubbling phases.  
_Available in release 0.11.0_

## Syntax
**Dom.RequestAnimationFrame** _fnCallback_

## Parameters
- The _fnCallback_ parameter is a reference to the function or sub which will be executed.

## Example
```qbasic
Import Dom From "lib/web/dom.bas"

Dim As Object panel, textbox
panel = Dom.Create("div")
textbox = Dom.Create("textarea", panel)
textbox.style.width = "640px"
textbox.style.height = "100px"
Dom.Event textbox, "keydown", @OnKeydown

Do
    Cls
    Locate Rnd * Height, Rnd * (Width - 8)
    Print Time$
    _Limit 1
Loop

' When executing, QBJS captures all keyboard input
' Stop propagation on the keydown event to allow the
' control to receive the event
Sub OnKeydown (event As Object)
    Dom.StopPropagation event
End Sub
```

## See Also
[Dom.Event](Dom.Event)  
[JavaScript - Event: stopPropagation()](https://developer.mozilla.org/en-US/docs/Web/API/Event/stopPropagation)