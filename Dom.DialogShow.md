Displays the specified dialog element as a non-modal dialog.  
A non-modal dialog is one where users can interact with content outside/behind the open dialog.  
_Available in release 0.11.0_

## Syntax
**Dom.DialogShow** _dlg_

## Parameters
* The _dlg_ parameter specifies the HTML dialog element to show.

## Example
```qbasic
Import Dom From "lib/web/dom.bas"

Screen NewImage(320, 200, 32)

Dim Shared dlg As Object
dlg = Dom.Create("dialog", , _
    "<p>This is a popup dialog.</p>" + _
    "<button id='btn-close'>Close</button>")

Dim btnClickMe As Object
btnClickMe = Dom.Create("button", ,"Click Me!")
Dom.Event btnClickMe, "click", @OnBtnClickMe

Dim btnClose As Object
btnClose = Dom.Get("btn-close")
Dom.Event btnClose, "click", @OnBtnClose

Print "Press any key to show the dialog..."
Sleep

' The "click me" button will respond to events
' when the dialog is opened in this mode.
Dom.DialogShow dlg

Sub OnBtnClose
    Dom.DialogClose dlg
End Sub

Sub OnBtnClickMe
    Print "You clicked me!"
End Sub
```

## See Also
[Dom.DialogClose](Dom.DialogClose)  
[Dom.DialogShowModal](Dom.DialogShowModal)  
[JavaScript HTMLDialogElement: show()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/show)