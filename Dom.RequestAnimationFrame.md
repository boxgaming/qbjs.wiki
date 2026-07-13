Tells the browser you wish to perform an animation. It requests the browser to call a user-supplied callback function before the next repaint.

The frequency of calls to the callback function will generally match the display refresh rate. The most common refresh rate is 60hz, (60 cycles/frames per second), though 75hz, 120hz, and 144hz are also widely used. RequestAnimationFrame calls are paused in most browsers when running in background tabs or hidden iframes, in order to improve performance and battery life.

_**NOTE**: Your callback function must call Dom.RequestAnimationFrame again if you want to animate another frame._

_Available in release 0.11.0_

## Syntax
**Dom.RequestAnimationFrame** _fnCallback_

## Parameters
- The _fnCallback_ parameter is a reference to the function or sub which will be executed.

## Example
```qbasic
Import Dom From "lib/web/dom.bas"

Dom.RequestAnimationFrame @RenderFrame

Sub RenderFrame
    For i = 1 To 500
        Circle (Rnd*640, Rnd*480), Rnd*100+50, Rnd*14+1
    Next i
    
    Dom.RequestAnimationFrame @RenderFrame
End Sub
```

## See Also
[Sys.SetTimeout](Sys.SetTimeout)  
[JavaScript - window.requestAnimationFrame()](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)