The following table lists the QBasic and QB64 keywords that are currently supported by QBJS. If not listed here then the assumption can be made that the keyword is not supported.  This page will be updated as additional keyword support is added.

## QBasic 4.5 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[Abs](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/ABS)|Full||
|[Asc](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/ASC)|Full||
|[Atn](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/ATN)|Full||
|[Beep](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/BEEP)|Full||
|[Call](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/CALL)|Full||
|[Chr$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/CHR$)|Full||
|[Cls](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/CLS)|Partial|No support for optional method parameter. Entire screen will be cleared regardless of selected method.|
|[Circle](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/CIRCLE)|Partial|No support for optional aspect parameter|
|[Color](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/COLOR)|Partial|RGB colors only supported when created with one of the supported RGB functions. <br/>Legacy 256 color table supported regardless of screen mode.|
|[Command$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/COMMAND$)|Limited|Always returns an empty string|
|[Cos](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/COS)|Full||
|[Csrlin](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/CSRLIN)|Full||
|[Cvi](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/CVI)|Full||
|[Cvl](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/CVL)|Full||
|[Dim](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/DIM)|Full||
|[Draw](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/DRAW)|Full||
|[ReDim](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/REDIM)|Full||
|[Do...Loop](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/DO...LOOP)|Full||
|[End](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/END)|Partial|Optional return code parameter is ignored|
|[Exit](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/EXIT)|Full||
|[Exp](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/EXP)|Full||
|[Fix](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/FIX)|Full||
|[For...Next](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/FOR...NEXT)|Full||
|[Function](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/FUNCTION)|Full||
|[Hex$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/HEX$)|Full||
|[If...Then](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/IF...THEN)|Partial|No support for "IF _(condition)_ GOTO"
|[InKey$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/INKEY$)|Full||
|[Input](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/INPUT)|Full||
|[InStr](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/INSTR)|Full||
|[Int](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/INT)|Full||
|[LBound](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LBOUND)|Full||
|[LCase$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LCASE$)|Full||
|[Left$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LEFT$)|Full||
|[Len](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LEN)|Full||
|[Line](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LINE)|Partial|No support for dashed/dotted line patterns|
|[Line Input](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LINE_INPUT)|Full||
|[Locate](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LOCATE)|Partial|Only monotype font 16 supported at present|
|[Log](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LOG)|Full||
|[LTrim$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LTRIM$)|Full||
|[Mid$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/MID$)|Partial|Only the Mid$ function is supported at present|
|[Mki$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/MKI$)|Full||
|[Mkl$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/MKL$)|Full||
|[Oct](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/OCT$)|Full||
|[Paint](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/PAINT)|Partial|Tiling patterns are not currently supported for the fillColor parameter|
|[Point](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/POINT)|Full||
|[Pos](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/POS)|Full||
|[PReset](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/PRESET)|Full||
|[Print](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/PRINT)|Partial|No file handle support|
|[PSet](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/PSET)|Full||
|[Right$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RIGHT$)|Full||
|[RTrim$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RTRIM$)|Full||
|[Rnd](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RND)|Partial|Parameters passed to this method are ignored.  A new random number is generated for each call.|
|[Screen](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SCREEN)|Partial|Optional active_page and visual_page parameters are not supported.|
|[Select Case](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SELECT_CASE)|Partial|No support currently for "SELECT EVERYCASE" or "CASE [lowerValue] TO [upperValue]|
|[Space$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SPACE)|Full||
|[String$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/STRING$)|Full||
|[Sgn](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SGN)|Full||
|[Sin](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SIN)|Full||
|[Sleep](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SLEEP)|Full||
|[Sqr](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SQR)|Full||
|[Str$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/STR$)|Full||
|[Sub](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SUB)|Full||
|[Swap](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SWAP)|Full||
|[System](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SYSTEM)|Partial|Optional return code parameter is ignored|
|[Tan](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/TAN)|Full||
|[Time$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/TIME$)|Full||
|[Timer](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/TIMER)|Partial|Not currently supporting the optional accuracy parameter.|
|[UBound](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/UBOUND)|Full||
|[UCase$](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/UCASE$)|Full||
|[Val](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/VAL)|Full||
|[While...WEnd](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/WHILE...WEND)|Full||
|[Window](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/WINDOW)|Full||

## QB64 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[_Alpha](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/ALPHA)|Partial|Optional imageHandle parameter is not supported|
|[_Alpha32](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/ALPHA32)|Full||
|[_Atan2](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/ATAN2)|Full||
|[_AutoDisplay](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/AUTODISPLAY)|Limited|Always returns true (-1). <br/>QBJS display refresh is always handled automatically. This method is included for compatibility.|
|[_Blue](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/BLUE)|Partial|Optional imageHandle parameter is not supported|
|[_Blue32](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/BLUE32)|Full||
|[_Continue](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/CONTINUE)|Full||
|[_Cosh](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/COSH)|Full||
|[_CopyImage](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/COPYIMAGE)|Full||
|[_D2R](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/D2R)|Full||
|[_Delay](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/DELAY)|Full||
|[_Dest](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/DEST)|Full||
|[_Display](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/DISPLAY)|Limited|Sub version of this method has no effect.  Function always returns 0. <br/>QBJS display refresh is handled automatically.  This method is included for compatibility.|
|[_FontHeight](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/FONTHEIGHT)|Partial|Only monotype default font 16 supported at present|
|[_FontWidth](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/FONTWIDTH)|Partial|Only monotype default font 16 supported at present|
|[_FreeImage](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/FREEIMAGE)|Full||
|[_FullScreen](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/FULLSCREEN)|Partial|At present _STRETCH and _SQUAREPIXELS and _SMOOTH keywords are ignored.<br/> All calls to _FullScreen except for ``` _FullScreen _OFF ``` are equivalent to the following in QB64:<br/> ``` _FullScreen _SQUAREPIXELS _SMOOTH ```|
|[_Green](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/GREEN)|Partial|Optional imageHandle parameter is not supported|
|[_Green32](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/GREEN32)|Full||
|[_Height](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/HEIGHT)|Full||
|[_InStrRev](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/INSTRREV)|Full||
|[_KeyClear](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/KEYCLEAR)|Partial|Option 3 has no effect for buffer parameter as there is no support for INP(&H60) buffer.|
|[_KeyDown](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/KEYDOWN)|Full||
|[_KeyHit](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/KEYHIT)|Full||
|[_Limit](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LIMIT)|Full||
|[_LoadImage](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/LOADIMAGE)|Full||
|[_MouseButton](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/MOUSEINPUT)|Full||
|[_MouseInput](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/MOUSEINPUT)|Partial|Not currently detecting scroll wheel events.|
|[_MouseX](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/MOUSEX)|Full||
|[_MouseY](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/MOUSEY)|Full||
|[_NewImage](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/NEWIMAGE)|Full||
|[_Pi](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/PI)|Full||
|[_PrintString](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/PRINTSTRING)|Partial|Optional imageHandle parameter is not supported|
|[_PrintWidth](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/PRINTWIDTH)|Partial|Only monotype font 16 supported at present|
|[_PutImage](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/PUTIMAGE)|Partial|Images are not reversed when dx2 and dy2 are greater than dx1 and dy1.|
|[_R2D](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/R2D)|Full||
|[_Red](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RED)|Partial|The optional imageHandle parameter is not supported|
|[_Red32](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RED32)|Full||
|[_Resize](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RESIZE)|Full||
|[_ResizeHeight](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RESIZEHEIGHT)|Full||
|[_ResizeWidth](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RESIZEWIDTH)|Full||
|[_RGB](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RGB)|Partial|The optional imageHandle parameter is not supported|
|[_RGBA](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RGBA)|Partial|The optional imageHandle parameter is not supported|
|[_RGB32](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RGB32)|Full||
|[_RGBA32](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/RGBA32)|Full||
|[_Round](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/ROUND)|Full||
|[_ScreenExists](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SCREENEXISTS)|Limited|Always returns true|
|[_Sinh](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SINH)|Full||
|[_SndClose](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SNDCLOSE)|Full||
|[_SndLoop](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SNDLOOP)|Full||
|[_SndOpen](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SNDOPEN)|Full||
|[_SndPause](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SNDPAUSE)|Full||
|[_SndPlay](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SNDPLAY)|Full||
|[_SndStop](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SNDSTOP)|Full||
|[_SndVol](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/SNDVOL)|Full||
|[_Title](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/TITLE)|Full||
|[_Trim](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/TRIM)|Full||
|[_Width](https://www.studiopond.uk/qb64wiki/www.qb64.org/wiki/WIDTH)|Full||

## QBJS Keywords
|Keyword|Description|
|-------|-----------|
|[[Export]]|Specifies a Sub, Function or Const that will be accessible in an exported module.|
|[[Import]]|Imports an external module for use in the calling program.|
|[[IncludeJS]]|Includes a javascript library for use by the current program.|

## QBJS Standard Modules
In an effort to provide the ability for the language to grow in a scalable, modular manner beyond the original QBasic and QB64 built-in keywords, QBJS has introduced the concept of importable modules.  The bulk of features added beyond the original core keywords will be provided as standard, optional library modules which can be imported as needed.

### Dom
This module provides access to the current web page's document object model.
```vb
Import Dom From "lib/web/dom.bas"
```  
|Keyword|Description|
|-------|-----------|
|[[Dom.Add]]|Adds an existing html element to a new parent element.|
|[[Dom.Alert]]|Instructs the browser to display a dialog with an optional message, and to wait until the user dismisses the dialog.|
|[[Dom.Confirm]]|Instructs the browser to display a dialog with an optional message, and to wait until the user either confirms or cancels the dialog.|
|[[Dom.Container]]|Returns the outermost containing html element for the QBJS application.|
|[[Dom.Create]]|Creates a new html element and adds it to the current page.|
|[[Dom.Event]]|Registers an event handler method that will be triggered when the specified event is fired.|
|[[Dom.Get]]|Returns an html element for a specified id.|
|[[Dom.GetImage]]|Returns the html canvas element associated with a QB image.|
|[[Dom.Remove]]|Removes an html element from the page.|
|[[Dom.Prompt]]|Instructs the browser to display a dialog with an optional message prompting the user to input some text, and to wait until the user either submits the text or cancels the dialog.|

### Storage
This module provides access to the browser local and session storage.
```vb
Import Storage From "lib/web/storage.bas"
```  
|Keyword|Description|
|-------|-----------|
|[[Storage.Clear]]|Clears all values from the browser storage.|
|[[Storage.Get]]|Returns a value from browser storage identified by the storage key.|
|[[Storage.Key]]|Returns the key from browser storage identified by the key's index.|
|[[Storage.Length]]|Returns the number of values stored in browser storage.|
|[[Storage.Remove]]|Removes a value from browser storage identified by the storage key.|
|[[Storage.Set]]|Sets value in browser storage identified by the storage key.|
