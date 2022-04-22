Future updates for planned releases will be maintained here as the project progresses.  

_Note: Items with strikethrough text indicate that the fix/enhancement has been pushed to the [QBJS-Dev](https://boxgm.itch.io/qbjs-dev) server._

### 0.4.0-beta
#### Enhancements
* Add support for touch events on mobile
* Scale canvas to screen size when in fullscreen mode
  * Add support for _FullScreen keyword
* ~Add support for module imports via new Import/Export keywords~
* ~Add support to export compiled program and dependencies to a standalone zip file~
* Update Screen, _Width, and _Height methods to support character-based screen sizing
* Add support for additional QBasic/QB64 Keywords
  * Paint
  * Csrlin
  * Point
  * Preset

### Future - Unscheduled
#### Fixes
* Function calls prefixed with the negative operator (e.g. -_WIDTH) are not converting properly.  
  _Workaround: Wrap function call in extra parenthesis (e.g. -(\_WIDTH) )_

#### Enhancements
* Add support for Data/Read/Restore
* Performance enhancements for array operations
* Update parser to not be reliant on spacing that is optional in QBasic/QB64 for proper conversion
* Show runtime errors traced back to line in basic source in console window
* Add support for _MapTriangle
* Add support for addition QBasic/QB64 Keywords
  * Draw
  * Play
  * Window
  * View
