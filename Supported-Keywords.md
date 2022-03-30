The following table lists the QBasic and QB64 keywords that are currently supported by QBJS. If not listed here then the assumption can be made that the keyword is not supported.  This page will be updated as additional keyword support is added.

## QBasic 4.5 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[Abs](https://wiki.qb64.org/wiki/ABS)|Full||
|[Asc](https://wiki.qb64.org/wiki/ASC)|Full||
|[Atn](https://wiki.qb64.org/wiki/ATN)|Full||
|[Call](https://wiki.qb64.org/wiki/CALL)|Full||
|[Chr$](https://wiki.qb64.org/wiki/CHR$)|Full||
|[Cls](https://wiki.qb64.org/wiki/CLS)|Partial|No support for optional method parameter. Entire screen will be cleared regardless of selected method.|
|[Circle](https://wiki.qb64.org/wiki/CIRCLE)|Partial|No support for optional aspect parameter|
|[Color](https://wiki.qb64.org/wiki/COLOR)|Partial|RGB colors only supported when created with one of the supported RGB functions. <br/>Legacy 256 color table supported regardless of screen mode.|
|[Command$](https://wiki.qb64.org/wiki/COMMAND$)|Limited|Always returns an empty string|
|[Cos](https://wiki.qb64.org/wiki/COS)|Full||
|[Cvi](https://wiki.qb64.org/wiki/CVI)|Full||
|[Cvl](https://wiki.qb64.org/wiki/CVL)|Full||
|[Dim](https://wiki.qb64.org/wiki/DIM)|Full||
|[ReDim](https://wiki.qb64.org/wiki/REDIM)|Full||
|[Do...Loop](https://wiki.qb64.org/wiki/DO...LOOP)|Full||
|[End](https://wiki.qb64.org/wiki/END)|Partial|Optional return code parameter is ignored|
|[Exit](https://wiki.qb64.org/wiki/EXIT)|Full||
|[Exp](https://wiki.qb64.org/wiki/EXP)|Full||
|[Fix](https://wiki.qb64.org/wiki/FIX)|Full||
|[For...Next](https://wiki.qb64.org/wiki/FOR...NEXT)|Full||
|[Function](https://wiki.qb64.org/wiki/FUNCTION)|Full||
|[If...Then](https://wiki.qb64.org/wiki/IF...THEN)|Partial|No support for "IF _(condition)_ GOTO"
|[InKey$](https://wiki.qb64.org/wiki/INKEY$)|Full||
|[Input](https://wiki.qb64.org/wiki/INPUT)|Full||
|[InStr](https://wiki.qb64.org/wiki/INSTR)|Full||
|[Int](https://wiki.qb64.org/wiki/INT)|Full||
|[LBound](https://wiki.qb64.org/wiki/LBOUND)|Full||
|[LCase$](https://wiki.qb64.org/wiki/LCASE$)|Full||
|[Left$](https://wiki.qb64.org/wiki/LEFT$)|Full||
|[Len](https://wiki.qb64.org/wiki/LEN)|Full||
|[Line](https://wiki.qb64.org/wiki/LINE)|Partial|No support for dashed/dotted line patterns|
|[Line Input](https://wiki.qb64.org/wiki/LINE_INPUT)|Full||
|[Locate](https://wiki.qb64.org/wiki/LOCATE)|Partial|Only monotype font 16 supported at present|
|[Log](https://wiki.qb64.org/wiki/LOG)|Full||
|[LTrim$](https://wiki.qb64.org/wiki/LTRIM$)|Full||
|[Mid$](https://wiki.qb64.org/wiki/MID$)|Full||
|[Mki$](https://wiki.qb64.org/wiki/MKI$)|Full||
|[Mkl$](https://wiki.qb64.org/wiki/MKL$)|Full||
|[Print](https://wiki.qb64.org/wiki/PRINT)|Partial|No file handle support|
|[PSet](https://wiki.qb64.org/wiki/PSET)|Full||
|[Right$](https://wiki.qb64.org/wiki/RIGHT$)|Full||
|[RTrim$](https://wiki.qb64.org/wiki/RTRIM$)|Full||
|[Rnd](https://wiki.qb64.org/wiki/RND)|Partial|Parameters passed to this method are ignored.  A new random number is generated for each call.|
|[Screen](https://wiki.qb64.org/wiki/SCREEN)|Partial|Optional active_page and visual_page parameters are not supported.|
|[Select Case](https://wiki.qb64.org/wiki/SELECT_CASE)|Partial|No support currently for "SELECT EVERYCASE" or "CASE [lowerValue] TO [upperValue]|
|[Space$](https://wiki.qb64.org/wiki/SPACE)|Full||
|[String$](https://wiki.qb64.org/wiki/STRING$)|Full||
|[Sgn](https://wiki.qb64.org/wiki/SGN)|Full||
|[Sin](https://wiki.qb64.org/wiki/SIN)|Full||
|[Sleep](https://wiki.qb64.org/wiki/SLEEP)|Full||
|[Sqr](https://wiki.qb64.org/wiki/SQR)|Full||
|[Str$](https://wiki.qb64.org/wiki/STR$)|Full||
|[Sub](https://wiki.qb64.org/wiki/SUB)|Full||
|[Swap](https://wiki.qb64.org/wiki/SWAP)|Full||
|[System](https://wiki.qb64.org/wiki/SYSTEM)|Partial|Optional return code parameter is ignored|
|[Tan](https://wiki.qb64.org/wiki/TAN)|Full||
|[Timer](https://wiki.qb64.org/wiki/TIMER)|Partial|Not currently supporting the optional accuracy parameter.|
|[UBound](https://wiki.qb64.org/wiki/UBOUND)|Full||
|[UCase$](https://wiki.qb64.org/wiki/UCASE$)|Full||
|[Val](https://wiki.qb64.org/wiki/VAL)|Full||
|[While...WEnd](https://wiki.qb64.org/wiki/WHILE...WEND)|Full||

## QB64 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[_Alpha](https://wiki.qb64.org/wiki/ALPHA)|Partial|Optional imageHandle parameter is not supported|
|[_Alpha32](https://wiki.qb64.org/wiki/ALPHA32)|Full||
|[_Atan2](https://wiki.qb64.org/wiki/ATAN2)|Full||
|[_AutoDisplay](https://wiki.qb64.org/wiki/AUTODISPLAY)|Limited|Always returns true (-1). <br/>QBJS display refresh is always handled automatically. This method is included for compatibility.|
|[_Blue](https://wiki.qb64.org/wiki/BLUE)|Partial|Optional imageHandle parameter is not supported|
|[_Blue32](https://wiki.qb64.org/wiki/BLUE32)|Full||
|[_Continue](https://wiki.qb64.org/wiki/CONTINUE)|Full||
|[_CopyImage](https://wiki.qb64.org/wiki/COPYIMAGE)|Full||
|[_Delay](https://wiki.qb64.org/wiki/DELAY)|Full||
|[_Dest](https://wiki.qb64.org/wiki/DEST)|Full||
|[_Display](https://wiki.qb64.org/wiki/DISPLAY)|Limited|Sub version of this method has no effect.  Function always returns 0. <br/>QBJS display refresh is handled automatically.  This method is included for compatibility.|
|[_FontHeight](https://wiki.qb64.org/wiki/FONTHEIGHT)|Partial|Only monotype default font 16 supported at present|
|[_FontWidth](https://wiki.qb64.org/wiki/FONTWIDTH)|Partial|Only monotype default font 16 supported at present|
|[_FreeImage](https://wiki.qb64.org/wiki/FREEIMAGE)|Full||
|[_Green](https://wiki.qb64.org/wiki/GREEN)|Partial|Optional imageHandle parameter is not supported|
|[_Green32](https://wiki.qb64.org/wiki/GREEN32)|Full||
|[_Height](https://wiki.qb64.org/wiki/HEIGHT)|Full||
|[_InStrRev](https://wiki.qb64.org/wiki/INSTRREV)|Full||
|[_KeyClear](https://wiki.qb64.org/wiki/KEYCLEAR)|Partial|Option 3 has no effect for buffer parameter as there is no support for INP(&H60) buffer.|
|[_KeyDown](https://wiki.qb64.org/wiki/KEYDOWN)|Full||
|[_KeyHit](https://wiki.qb64.org/wiki/KEYHIT)|Full||
|[_Limit](https://wiki.qb64.org/wiki/LIMIT)|Full||
|[_LoadImage](https://wiki.qb64.org/wiki/LOADIMAGE)|Full||
|[_MouseButton](https://wiki.qb64.org/wiki/MOUSEINPUT)|Full||
|[_MouseInput](https://wiki.qb64.org/wiki/MOUSEINPUT)|Partial|Not currently detecting scroll wheel events.|
|[_MouseX](https://wiki.qb64.org/wiki/MOUSEX)|Full||
|[_MouseY](https://wiki.qb64.org/wiki/MOUSEY)|Full||
|[_NewImage](https://wiki.qb64.org/wiki/NEWIMAGE)|Full||
|[_Pi](https://wiki.qb64.org/wiki/PI)|Full||
|[_PrintString](https://wiki.qb64.org/wiki/PRINTSTRING)|Partial|Optional imageHandle parameter is not supported|
|[_PrintWidth](https://wiki.qb64.org/wiki/PRINTWIDTH)|Partial|Only monotype font 16 supported at present|
|[_PutImage](https://wiki.qb64.org/wiki/PUTIMAGE)|Partial|Images are not reversed when dx2 and dy2 are greater than dx1 and dy1.|
|[_Red](https://wiki.qb64.org/wiki/RED)|Partial|The optional imageHandle parameter is not supported|
|[_Red32](https://wiki.qb64.org/wiki/RED32)|Full||
|[_Resize](https://wiki.qb64.org/wiki/RESIZE)|Full||
|[_ResizeHeight](https://wiki.qb64.org/wiki/RESIZEHEIGHT)|Full||
|[_ResizeWidth](https://wiki.qb64.org/wiki/RESIZEWIDTH)|Full||
|[_RGB](https://wiki.qb64.org/wiki/RGB)|Partial|The optional imageHandle parameter is not supported|
|[_RGBA](https://wiki.qb64.org/wiki/RGBA)|Partial|The optional imageHandle parameter is not supported|
|[_RGB32](https://wiki.qb64.org/wiki/RGB32)|Full||
|[_RGBA32](https://wiki.qb64.org/wiki/RGBA32)|Full||
|[_Round](https://wiki.qb64.org/wiki/ROUND)|Full||
|[_ScreenExists](https://wiki.qb64.org/wiki/SCREENEXISTS)|Limited|Always returns true|
|[_SndClose](https://wiki.qb64.org/wiki/SNDCLOSE)|Full||
|[_SndLoop](https://wiki.qb64.org/wiki/SNDLOOP)|Full||
|[_SndOpen](https://wiki.qb64.org/wiki/SNDOPEN)|Full||
|[_SndPause](https://wiki.qb64.org/wiki/SNDPAUSE)|Full||
|[_SndPlay](https://wiki.qb64.org/wiki/SNDPLAY)|Full||
|[_SndStop](https://wiki.qb64.org/wiki/SNDSTOP)|Full||
|[_SndVol](https://wiki.qb64.org/wiki/SNDVOL)|Full||
|[_Title](https://wiki.qb64.org/wiki/TITLE)|Full||
|[_Trim](https://wiki.qb64.org/wiki/TRIM)|Full||
|[_Width](https://wiki.qb64.org/wiki/WIDTH)|Full||

## QBJS Keywords
|Keyword|Description|
|-------|-----------|
|[[Alert]]|Instructs the browser to display a dialog with an optional message, and to wait until the user dismisses the dialog.|
|[[Confirm]]|Instructs the browser to display a dialog with an optional message, and to wait until the user either confirms or cancels the dialog.|
|[[DomAdd]]|Adds an existing html element to a new parent element.|
|[[DomContainer]]|Returns the outermost containing html element for the QBJS application.|
|[[DomCreate]]|Creates a new html element and adds it to the current page.|
|[[DomEvent]]|Registers an event handler method that will be triggered when the specified event is fired.|
|[[DomGet]]|Returns an html element for a specified id.|
|[[DomGetImage]]|Returns the html canvas element associated with a QB image.|
|[[DomRemove]]|Removes an html element from the page.|
|[[Prompt]]|Instructs the browser to display a dialog with an optional message prompting the user to input some text, and to wait until the user either submits the text or cancels the dialog.|
|[[StorageClear]]|Clears all values from the browser storage.|
|[[StorageGet]]|Returns a value from browser storage identified by the storage key.|
|[[StorageKey]]|Returns the key from browser storage identified by the key's index.|
|[[StorageLength]]|Returns the number of values stored in browser storage.|
|[[StorageRemove]]|Removes a value from browser storage identified by the storage key.|
|[[StorageSet]]|Sets value in browser storage identified by the storage key.|
