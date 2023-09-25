Registers an event handler method that will be triggered when the specified event is fired.

## Syntax
**Dom.Event** _element_, _eventType$_, _eventMethod_

## Parameters
* The _element_ parameter indicates for which element the event should be registered.  
  It can be either the object returned from a previous [Dom.Create](Dom.Create) method or [Dom.Get](Dom.Get) method or the String id of the element to remove.  
* The _eventType$_ parameter is the name of the event for which the method is being registered (i.e. "click", "change", "mousemove").
* The event method indicates which method or sub should be called when the event is fired.  
  The sub or function name should be prefixed with "sub_" or "func_" respectively.

## Examples
_Example1_: Create a new html BUTTON element and print a message to the main screen canvas when it is clicked.
```vb
Dim panel, btn
panel = Dom.Create("div")
btn = Dom.Create("button", panel, "Push Me")

Dom.Event btn, "click", sub_OnButtonClick

Sub OnButtonClick
    Print "The button was clicked."
End Sub
```

## See Also
[Dom.Add](Dom.Add)
[Dom.Container](Dom.Container)
[Dom.Create](Dom.Create)
[Dom.Get](Dom.Get)
[Dom.GetImage](Dom.GetImage)
[Dom.Remove](Dom.Remove)