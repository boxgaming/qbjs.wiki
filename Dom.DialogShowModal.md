Displays the specified dialog element as a modal dialog, over the top of any other dialogs or elements that might be visible.  
_Available in release 0.11.0_

## Syntax
**Dom.DialogShowModal** _dlg_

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

' The "click me" button will not respond to events
' while the dialog is open in this mode.
Dom.DialogShowModal dlg

Sub OnBtnClose
    Dom.DialogClose dlg
End Sub

Sub OnBtnClickMe
    Print "You clicked me!"
End Sub
```
### Output
```
DIV: File
DIV: Edit
DIV: Help
```

## See Also
[Dom.DialogClose](Dom.DialogClose)  
[Dom.DialogShow](Dom.DialogShow)  
[JavaScript HTMLDialogElement: showModal()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal)