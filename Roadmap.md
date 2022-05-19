Future updates for planned releases will be maintained here as the project progresses.  

_Note: Items with strikethrough text indicate that the fix/enhancement has been pushed to the [QBJS-Dev](https://boxgm.itch.io/qbjs-dev) server._

### 0.5.0-beta
#### Fixes
* Function calls prefixed with the negative operator (e.g. -_WIDTH) are not converting properly.  
  _Workaround: Wrap function call in extra parenthesis (e.g. -(\_WIDTH) )_
* Add support for comma-separated Next statements
* Add support for comma-separated Const declarations
* Syntax error when optional color parameter is not specified on Line command but B or BF option is

#### Enhancements
* Add support for Data/Read/Restore
* Allow QB64 keywords to be referenced with or without leading underscore
* Update parser to not be reliant on spacing that is optional in QBasic/QB64 for proper conversion
* Show runtime errors traced back to line in basic source in console window
* Add support for addition QBasic/QB64 Keywords
  * Play
  * View
* Enable virtual keyboard for keyboard input on mobile (InKey$)

### Future - Unscheduled
#### Enhancements
* Add support for _MapTriangle
* Performance enhancements for array operations
