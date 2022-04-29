The following table lists the QBasic and QB64 keywords that are currently supported by QBJS. If not listed here then the assumption can be made that the keyword is not supported.  This page will be updated as additional keyword support is added.

## QBasic 4.5 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[Abs](https://wiki.qb64.dev/qb64wiki/index.php/ABS)|Full||
|[Asc](https://wiki.qb64.dev/qb64wiki/index.php/ASC)|Full||
|[Atn](https://wiki.qb64.dev/qb64wiki/index.php/ATN)|Full||
|[Beep](https://wiki.qb64.dev/qb64wiki/index.php/BEEP)|Full||
|[Call](https://wiki.qb64.dev/qb64wiki/index.php/CALL)|Full||
|[Chr$](https://wiki.qb64.dev/qb64wiki/index.php/CHR$)|Full||
|[Cls](https://wiki.qb64.dev/qb64wiki/index.php/CLS)|Partial|No support for optional method parameter. Entire screen will be cleared regardless of selected method.|
|[Circle](https://wiki.qb64.dev/qb64wiki/index.php/CIRCLE)|Partial|No support for optional aspect parameter|
|[Color](https://wiki.qb64.dev/qb64wiki/index.php/COLOR)|Partial|RGB colors only supported when created with one of the supported RGB functions. <br/>Legacy 256 color table supported regardless of screen mode.|
|[Command$](https://wiki.qb64.dev/qb64wiki/index.php/COMMAND$)|Limited|Always returns an empty string|
|[Cos](https://wiki.qb64.dev/qb64wiki/index.php/COS)|Full||
|[Csrlin](https://wiki.qb64.dev/qb64wiki/index.php/CSRLIN)|Full||
|[Cvi](https://wiki.qb64.dev/qb64wiki/index.php/CVI)|Full||
|[Cvl](https://wiki.qb64.dev/qb64wiki/index.php/CVL)|Full||
|[Dim](https://wiki.qb64.dev/qb64wiki/index.php/DIM)|Full||
|[Draw](https://wiki.qb64.dev/qb64wiki/index.php/DRAW)|Full||
|[ReDim](https://wiki.qb64.dev/qb64wiki/index.php/REDIM)|Full||
|[Do...Loop](https://wiki.qb64.dev/qb64wiki/index.php/DO...LOOP)|Full||
|[End](https://wiki.qb64.dev/qb64wiki/index.php/END)|Partial|Optional return code parameter is ignored|
|[Exit](https://wiki.qb64.dev/qb64wiki/index.php/EXIT)|Full||
|[Exp](https://wiki.qb64.dev/qb64wiki/index.php/EXP)|Full||
|[Fix](https://wiki.qb64.dev/qb64wiki/index.php/FIX)|Full||
|[For...Next](https://wiki.qb64.dev/qb64wiki/index.php/FOR...NEXT)|Full||
|[Function](https://wiki.qb64.dev/qb64wiki/index.php/FUNCTION)|Full||
|[Hex$](https://wiki.qb64.dev/qb64wiki/index.php/HEX$)|Full||
|[If...Then](https://wiki.qb64.dev/qb64wiki/index.php/IF...THEN)|Partial|No support for "IF _(condition)_ GOTO"
|[InKey$](https://wiki.qb64.dev/qb64wiki/index.php/INKEY$)|Full||
|[Input](https://wiki.qb64.dev/qb64wiki/index.php/INPUT)|Full||
|[InStr](https://wiki.qb64.dev/qb64wiki/index.php/INSTR)|Full||
|[Int](https://wiki.qb64.dev/qb64wiki/index.php/INT)|Full||
|[LBound](https://wiki.qb64.dev/qb64wiki/index.php/LBOUND)|Full||
|[LCase$](https://wiki.qb64.dev/qb64wiki/index.php/LCASE$)|Full||
|[Left$](https://wiki.qb64.dev/qb64wiki/index.php/LEFT$)|Full||
|[Len](https://wiki.qb64.dev/qb64wiki/index.php/LEN)|Full||
|[Line](https://wiki.qb64.dev/qb64wiki/index.php/LINE)|Partial|No support for dashed/dotted line patterns|
|[Line Input](https://wiki.qb64.dev/qb64wiki/index.php/LINE_INPUT)|Full||
|[Locate](https://wiki.qb64.dev/qb64wiki/index.php/LOCATE)|Partial|Only monotype font 16 supported at present|
|[Log](https://wiki.qb64.dev/qb64wiki/index.php/LOG)|Full||
|[LTrim$](https://wiki.qb64.dev/qb64wiki/index.php/LTRIM$)|Full||
|[Mid$](https://wiki.qb64.dev/qb64wiki/index.php/MID$)|Full||
|[Mki$](https://wiki.qb64.dev/qb64wiki/index.php/MKI$)|Full||
|[Mkl$](https://wiki.qb64.dev/qb64wiki/index.php/MKL$)|Full||
|[Oct](https://wiki.qb64.dev/qb64wiki/index.php/OCT$)|Full||
|[Paint](https://wiki.qb64.dev/qb64wiki/index.php/PAINT)|Partial|Tiling patterns are not currently supported for the fillColor parameter|
|[Point](https://wiki.qb64.dev/qb64wiki/index.php/POINT)|Full||
|[Pos](https://wiki.qb64.dev/qb64wiki/index.php/POS)|Full||
|[PReset](https://wiki.qb64.dev/qb64wiki/index.php/PRESET)|Full||
|[Print](https://wiki.qb64.dev/qb64wiki/index.php/PRINT)|Partial|No file handle support|
|[PSet](https://wiki.qb64.dev/qb64wiki/index.php/PSET)|Full||
|[Right$](https://wiki.qb64.dev/qb64wiki/index.php/RIGHT$)|Full||
|[RTrim$](https://wiki.qb64.dev/qb64wiki/index.php/RTRIM$)|Full||
|[Rnd](https://wiki.qb64.dev/qb64wiki/index.php/RND)|Partial|Parameters passed to this method are ignored.  A new random number is generated for each call.|
|[Screen](https://wiki.qb64.dev/qb64wiki/index.php/SCREEN)|Partial|Optional active_page and visual_page parameters are not supported.|
|[Select Case](https://wiki.qb64.dev/qb64wiki/index.php/SELECT_CASE)|Partial|No support currently for "SELECT EVERYCASE" or "CASE [lowerValue] TO [upperValue]|
|[Space$](https://wiki.qb64.dev/qb64wiki/index.php/SPACE)|Full||
|[String$](https://wiki.qb64.dev/qb64wiki/index.php/STRING$)|Full||
|[Sgn](https://wiki.qb64.dev/qb64wiki/index.php/SGN)|Full||
|[Sin](https://wiki.qb64.dev/qb64wiki/index.php/SIN)|Full||
|[Sleep](https://wiki.qb64.dev/qb64wiki/index.php/SLEEP)|Full||
|[Sqr](https://wiki.qb64.dev/qb64wiki/index.php/SQR)|Full||
|[Str$](https://wiki.qb64.dev/qb64wiki/index.php/STR$)|Full||
|[Sub](https://wiki.qb64.dev/qb64wiki/index.php/SUB)|Full||
|[Swap](https://wiki.qb64.dev/qb64wiki/index.php/SWAP)|Full||
|[System](https://wiki.qb64.dev/qb64wiki/index.php/SYSTEM)|Partial|Optional return code parameter is ignored|
|[Tan](https://wiki.qb64.dev/qb64wiki/index.php/TAN)|Full||
|[Time$](https://wiki.qb64.dev/qb64wiki/index.php/TIME$)|Full||
|[Timer](https://wiki.qb64.dev/qb64wiki/index.php/TIMER)|Partial|Not currently supporting the optional accuracy parameter.|
|[UBound](https://wiki.qb64.dev/qb64wiki/index.php/UBOUND)|Full||
|[UCase$](https://wiki.qb64.dev/qb64wiki/index.php/UCASE$)|Full||
|[Val](https://wiki.qb64.dev/qb64wiki/index.php/VAL)|Full||
|[While...WEnd](https://wiki.qb64.dev/qb64wiki/index.php/WHILE...WEND)|Full||

## QB64 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[_Alpha](https://wiki.qb64.dev/qb64wiki/index.php/ALPHA)|Partial|Optional imageHandle parameter is not supported|
|[_Alpha32](https://wiki.qb64.dev/qb64wiki/index.php/ALPHA32)|Full||
|[_Atan2](https://wiki.qb64.dev/qb64wiki/index.php/ATAN2)|Full||
|[_AutoDisplay](https://wiki.qb64.dev/qb64wiki/index.php/AUTODISPLAY)|Limited|Always returns true (-1). <br/>QBJS display refresh is always handled automatically. This method is included for compatibility.|
|[_Blue](https://wiki.qb64.dev/qb64wiki/index.php/BLUE)|Partial|Optional imageHandle parameter is not supported|
|[_Blue32](https://wiki.qb64.dev/qb64wiki/index.php/BLUE32)|Full||
|[_Continue](https://wiki.qb64.dev/qb64wiki/index.php/CONTINUE)|Full||
|[_Cosh](https://wiki.qb64.dev/qb64wiki/index.php/COSH)|Full||
|[_CopyImage](https://wiki.qb64.dev/qb64wiki/index.php/COPYIMAGE)|Full||
|[_D2R](https://wiki.qb64.dev/qb64wiki/index.php/D2R)|Full||
|[_Delay](https://wiki.qb64.dev/qb64wiki/index.php/DELAY)|Full||
|[_Dest](https://wiki.qb64.dev/qb64wiki/index.php/DEST)|Full||
|[_Display](https://wiki.qb64.dev/qb64wiki/index.php/DISPLAY)|Limited|Sub version of this method has no effect.  Function always returns 0. <br/>QBJS display refresh is handled automatically.  This method is included for compatibility.|
|[_FontHeight](https://wiki.qb64.dev/qb64wiki/index.php/FONTHEIGHT)|Partial|Only monotype default font 16 supported at present|
|[_FontWidth](https://wiki.qb64.dev/qb64wiki/index.php/FONTWIDTH)|Partial|Only monotype default font 16 supported at present|
|[_FreeImage](https://wiki.qb64.dev/qb64wiki/index.php/FREEIMAGE)|Full||
|[_FullScreen](https://wiki.qb64.dev/qb64wiki/index.php/FULLSCREEN)|Partial|At present _STRETCH and _SQUAREPIXELS and _SMOOTH keywords are ignored.<br/> All calls to _FullScreen except for ``` _FullScreen _OFF ``` are equivalent to the following in QB64:<br/> ``` _FullScreen _SQUAREPIXELS _SMOOTH ```|
|[_Green](https://wiki.qb64.dev/qb64wiki/index.php/GREEN)|Partial|Optional imageHandle parameter is not supported|
|[_Green32](https://wiki.qb64.dev/qb64wiki/index.php/GREEN32)|Full||
|[_Height](https://wiki.qb64.dev/qb64wiki/index.php/HEIGHT)|Full||
|[_InStrRev](https://wiki.qb64.dev/qb64wiki/index.php/INSTRREV)|Full||
|[_KeyClear](https://wiki.qb64.dev/qb64wiki/index.php/KEYCLEAR)|Partial|Option 3 has no effect for buffer parameter as there is no support for INP(&H60) buffer.|
|[_KeyDown](https://wiki.qb64.dev/qb64wiki/index.php/KEYDOWN)|Full||
|[_KeyHit](https://wiki.qb64.dev/qb64wiki/index.php/KEYHIT)|Full||
|[_Limit](https://wiki.qb64.dev/qb64wiki/index.php/LIMIT)|Full||
|[_LoadImage](https://wiki.qb64.dev/qb64wiki/index.php/LOADIMAGE)|Full||
|[_MouseButton](https://wiki.qb64.dev/qb64wiki/index.php/MOUSEINPUT)|Full||
|[_MouseInput](https://wiki.qb64.dev/qb64wiki/index.php/MOUSEINPUT)|Partial|Not currently detecting scroll wheel events.|
|[_MouseX](https://wiki.qb64.dev/qb64wiki/index.php/MOUSEX)|Full||
|[_MouseY](https://wiki.qb64.dev/qb64wiki/index.php/MOUSEY)|Full||
|[_NewImage](https://wiki.qb64.dev/qb64wiki/index.php/NEWIMAGE)|Full||
|[_Pi](https://wiki.qb64.dev/qb64wiki/index.php/PI)|Full||
|[_PrintString](https://wiki.qb64.dev/qb64wiki/index.php/PRINTSTRING)|Partial|Optional imageHandle parameter is not supported|
|[_PrintWidth](https://wiki.qb64.dev/qb64wiki/index.php/PRINTWIDTH)|Partial|Only monotype font 16 supported at present|
|[_PutImage](https://wiki.qb64.dev/qb64wiki/index.php/PUTIMAGE)|Partial|Images are not reversed when dx2 and dy2 are greater than dx1 and dy1.|
|[_R2D](https://wiki.qb64.dev/qb64wiki/index.php/R2D)|Full||
|[_Red](https://wiki.qb64.dev/qb64wiki/index.php/RED)|Partial|The optional imageHandle parameter is not supported|
|[_Red32](https://wiki.qb64.dev/qb64wiki/index.php/RED32)|Full||
|[_Resize](https://wiki.qb64.dev/qb64wiki/index.php/RESIZE)|Full||
|[_ResizeHeight](https://wiki.qb64.dev/qb64wiki/index.php/RESIZEHEIGHT)|Full||
|[_ResizeWidth](https://wiki.qb64.dev/qb64wiki/index.php/RESIZEWIDTH)|Full||
|[_RGB](https://wiki.qb64.dev/qb64wiki/index.php/RGB)|Partial|The optional imageHandle parameter is not supported|
|[_RGBA](https://wiki.qb64.dev/qb64wiki/index.php/RGBA)|Partial|The optional imageHandle parameter is not supported|
|[_RGB32](https://wiki.qb64.dev/qb64wiki/index.php/RGB32)|Full||
|[_RGBA32](https://wiki.qb64.dev/qb64wiki/index.php/RGBA32)|Full||
|[_Round](https://wiki.qb64.dev/qb64wiki/index.php/ROUND)|Full||
|[_ScreenExists](https://wiki.qb64.dev/qb64wiki/index.php/SCREENEXISTS)|Limited|Always returns true|
|[_Sinh](https://wiki.qb64.dev/qb64wiki/index.php/SINH)|Full||
|[_SndClose](https://wiki.qb64.dev/qb64wiki/index.php/SNDCLOSE)|Full||
|[_SndLoop](https://wiki.qb64.dev/qb64wiki/index.php/SNDLOOP)|Full||
|[_SndOpen](https://wiki.qb64.dev/qb64wiki/index.php/SNDOPEN)|Full||
|[_SndPause](https://wiki.qb64.dev/qb64wiki/index.php/SNDPAUSE)|Full||
|[_SndPlay](https://wiki.qb64.dev/qb64wiki/index.php/SNDPLAY)|Full||
|[_SndStop](https://wiki.qb64.dev/qb64wiki/index.php/SNDSTOP)|Full||
|[_SndVol](https://wiki.qb64.dev/qb64wiki/index.php/SNDVOL)|Full||
|[_Title](https://wiki.qb64.dev/qb64wiki/index.php/TITLE)|Full||
|[_Trim](https://wiki.qb64.dev/qb64wiki/index.php/TRIM)|Full||
|[_Width](https://wiki.qb64.dev/qb64wiki/index.php/WIDTH)|Full||

## QBJS Keywords
|Keyword|Description|
|-------|-----------|
|[[Export]]|Specifies a Sub, Function or Const that will be accessible in an exported module.|
|[[Import]]|Imports an external module for use in the calling program.|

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
