Future updates for planned releases will be maintained here as the project progresses.  

_Note: Items with strikethrough text indicate that the fix/enhancement has been pushed to the [QBJS-Dev](https://boxgm.itch.io/qbjs-dev) server._

### v0.3.0-beta
#### Fixes
* ~~Cls is not resetting the text location to the top left of the screen.~~
* ~~_FreeImage is being reported as an unrecognized method~~
* ~~Using the "Call" keyword to call a sub with no arguments causes an error~~  
  ~~_Workaround: Remove the "Call" keyword_~~

#### Enhancements
* ~~Add parameter to launch QBJS in "Play" mode with no IDE (mode=play)~~
  * ~~Add mode selection on the share dialog to automatically add this parameter to the generated URL~~
* ~~Add support for additional string keywords:~~
  * ~~String$, Space$, Cvi, Cvl, Mkli, Mkl$~~
* ~~Add support for basic sound keywords:~~
  * ~~_SndOpen, _SndClose, _SndPlay, _SndLoop, _SndVol, _SndPause, _SndStop~~
* ~~Add Keywords to interact with the HTML Page / Browser~~
  * ~~Add DOM (Document Object Model) manipulation and event keywords:~~  
    ~~DomCreate, DomAdd, DomRemove, DomGet, DomGetImage, DomContainer, DomEvent~~
  * ~~Added support for standard web page message boxes:~~  
    ~~Alert, Confirm, Prompt~~
  * ~~Added support for local and session browser storage:~~  
    ~~StorageClear, StorageGet, StorageKey, StorageLength, StorageSet, StorageRemove~~
* ~~Add support for detecting browser window resize:~~
  * ~~Implement keywords: _Resize, _ResizeWidth, _ResizeHeight~~ 

### Future Unscheduled
#### Fixes
* Function calls prefixed with the negative operator (e.g. -_WIDTH) are not converting properly.  
  _Workaround: Wrap function call in extra parenthesis (e.g. -(\_WIDTH) )_

#### Enhancements
* Add support for touch events on mobile
* Add support for _MapTriangle
* Performance enhancements for array operations
* Update parser to not be reliant on spacing that is optional in QBasic/QB64 for proper conversion
* Show runtime errors traced back to line in basic source in console window
* Scale canvas to screen size when in fullscreen mode
  * Add support for _FullScreen keyword
