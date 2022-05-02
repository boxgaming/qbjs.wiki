Future updates for planned releases will be maintained here as the project progresses.  

_Note: Items with strikethrough text indicate that the fix/enhancement has been pushed to the [QBJS-Dev](https://boxgm.itch.io/qbjs-dev) server._

### 0.4.0-beta
#### Fixes
* ~Fix implementation of startAngle and endAngle parameters in Circle keyword~ 
* ~Improve accuracy of _Limit keyword by incorporating time elapsed since last loop iteration~
* ~Fix implementation of Val keyword to correctly convert strings with hexidecimal (&H), octal (&O), and binary (&B) prefix.~

#### Enhancements
* ~Add support for touch events on mobile~
  * ~Basic touch events are now mapped by default to mouse-state methods _MouseX, _MouseY, _MouseButton and _MouseInput~
  * ~More fine-grained touch event logic can be handled with the DomEvent method~
* ~Scale canvas to screen size when in fullscreen mode~
  * ~Add support for _FullScreen keyword~
* ~Add support for module imports via new Import/Export keywords~
* ~Add support to export compiled program and dependencies to a standalone zip file~
* ~Update Circle keyword to support optional aspect parameter~
* ~Add support for hex, oct and binary number literals~
* ~Add support for RGB colors defined with number literals
  (e.g. Line (100, 100)-(200, 200), &HFFFF0099, BF )~
* ~Update _NewImage, _Width, and _Height methods to support character-based screen sizing~
* ~Add support for additional QBasic/QB64 Keywords~
  * ~Beep~
  * ~Paint~
  * ~Csrlin~
  * ~Pos~
  * ~Point~
  * ~Preset~
  * ~Hex$~
  * ~Oct$~
  * ~_Cosh~
  * ~_Sinh~
  * ~_D2R~
  * ~_R2D~
  * ~Time$~
  * ~Draw~

### Future - Unscheduled
#### Fixes
* Function calls prefixed with the negative operator (e.g. -_WIDTH) are not converting properly.  
  _Workaround: Wrap function call in extra parenthesis (e.g. -(\_WIDTH) )_
* Add support for comma-separated Next statements
* Add support for comma-separated Const declarations

#### Enhancements
* Add support for Data/Read/Restore
* Performance enhancements for array operations
* Allow QB64 keywords to be referenced with or without leading underscore
* Update parser to not be reliant on spacing that is optional in QBasic/QB64 for proper conversion
* Show runtime errors traced back to line in basic source in console window
* Add support for addition QBasic/QB64 Keywords
  * Play
  * Window
  * View
* Add support for _MapTriangle
