The following table lists the QBasic and QB64 keywords that are currently supported by QBJS. If not listed here then the assumption can be made that the keyword is not supported.  This page will be updated as additional keyword support is added.

## QBasic 4.5 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[Abs](https://wiki.qb64.org/wiki/ABS)|Full||
|[Asc](https://wiki.qb64.org/wiki/ASC)|Full||
|[Atn](https://wiki.qb64.org/wiki/ATN)|Full||
|[Chr$](https://wiki.qb64.org/wiki/CHR$)|Full||
|[Cls](https://wiki.qb64.org/wiki/CLS)|Partial|No support for optional method and bgColor parameters|
|[Circle](https://wiki.qb64.org/wiki/CIRCLE)|Partial|No support for optional aspect parameter|
|[Color](https://wiki.qb64.org/wiki/COLOR)|Partial|Only supports colors defined with RGB/RGB32 at present|
|[Command$](https://wiki.qb64.org/wiki/COMMAND$)|Limited|Always returns an empty string|
|[Cos](https://wiki.qb64.org/wiki/COS)|Full||
|[Dim](https://wiki.qb64.org/wiki/DIM)|Full||
|[ReDim](https://wiki.qb64.org/wiki/REDIM)|Full||
|[Do...Loop](https://wiki.qb64.org/wiki/DO...LOOP)|Full||
|[End](https://wiki.qb64.org/wiki/END)|Partial|Optional return code parameter is ignored|
|[Exit](https://wiki.qb64.org/wiki/EXIT)|Full||
|[Exp](https://wiki.qb64.org/wiki/EXP)|Full||
|[Fix](https://wiki.qb64.org/wiki/FIX)|Full||
|[For...Next](https://wiki.qb64.org/wiki/FOR...NEXT)|Full||
|[Function](https://wiki.qb64.org/wiki/FUNCTION)|Full||
|[If...Then](https://wiki.qb64.org/wiki/IF...THEN)|Partial|No support for "IF _(condition)_ GOTO"<br/>Single-line If/Then/Else statements are not supported at present <br/>If/Then statements with ":" to combine additional lines are not supported at present
|[InKey$](https://wiki.qb64.org/wiki/INKEY$)|Partial|Non-printable key values do not match standard QBasic values. Control keys upper byte character codes are not being set.|
|[Input](https://wiki.qb64.org/wiki/INPUT)|Full||
|[InStr](https://wiki.qb64.org/wiki/INSTR)|Full||
|[Int](https://wiki.qb64.org/wiki/INT)|Full||
|[LCase$](https://wiki.qb64.org/wiki/LCASE$)|Full||
|[Left$](https://wiki.qb64.org/wiki/LEFT$)|Full||
|[Len](https://wiki.qb64.org/wiki/LEN)|Full||
|[Line](https://wiki.qb64.org/wiki/LINE)|Partial|No support for dashed/dotted line patterns|
|[Line Input](https://wiki.qb64.org/wiki/LINE_INPUT)|Full||
|[Locate](https://wiki.qb64.org/wiki/LOCATE)|Partial|Only monotype font 16 supported at present|
|[Log](https://wiki.qb64.org/wiki/LOG)|Full||
|[LTrim$](https://wiki.qb64.org/wiki/LTRIM$)|Full||
|[Mid$](https://wiki.qb64.org/wiki/MID$)|Full||
|[Print](https://wiki.qb64.org/wiki/PRINT)|Partial|No file handle support|
|[PSet](https://wiki.qb64.org/wiki/PSET)|Full||
|[Right$](https://wiki.qb64.org/wiki/RIGHT$)|Full||
|[RTrim$](https://wiki.qb64.org/wiki/RTRIM$)|Full||
|[Rnd](https://wiki.qb64.org/wiki/RND)|Partial|Parameters passed to this method are ignored.  A new random number is generated for each call.|
|[Screen](https://wiki.qb64.org/wiki/SCREEN)|Partial|Optional active_page and visual_page parameters are not supported.|
|[Select Case](https://wiki.qb64.org/wiki/SELECT_CASE)|Partial|No support currently for "SELECT EVERYCASE" or "CASE [lowerValue] TO [upperValue]|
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
|[UBound](https://wiki.qb64.org/wiki/UBOUND)|Partial|Not currently supporting the optional dimension parameter.|
|[UCase$](https://wiki.qb64.org/wiki/UCASE$)|Full||
|[Val](https://wiki.qb64.org/wiki/VAL)|Full||
|[While...WEnd](https://wiki.qb64.org/wiki/WHILE...WEND)|Full||

## QB64 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[_Alpha](https://wiki.qb64.org/wiki/ALPHA)|Partial|Optional imageHandle parameter is not supported|
|[_Alpha32](https://wiki.qb64.org/wiki/ALPHA32)|Full||
|[_Atan2](https://wiki.qb64.org/wiki/ATAN2)|Full||
|[_Blue](https://wiki.qb64.org/wiki/BLUE)|Partial|Optional imageHandle parameter is not supported|
|[_Blue32](https://wiki.qb64.org/wiki/BLUE32)|Full||
|[_Continue](https://wiki.qb64.org/wiki/CONTINUE)|Full||
|[_Delay](https://wiki.qb64.org/wiki/DELAY)|Full||
|[_FontHeight](https://wiki.qb64.org/wiki/FONTHEIGHT)|Partial|Only monotype default font 16 supported at present|
|[_FontWidth](https://wiki.qb64.org/wiki/FONTWIDTH)|Partial|Only monotype default font 16 supported at present|
|[_Green](https://wiki.qb64.org/wiki/GREEN)|Partial|Optional imageHandle parameter is not supported|
|[_Green32](https://wiki.qb64.org/wiki/GREEN32)|Full||
|[_Height](https://wiki.qb64.org/wiki/HEIGHT)|Full||
|[_InStrRev](https://wiki.qb64.org/wiki/INSTRREV)|Full||
|[_KeyDown](https://wiki.qb64.org/wiki/KEYDOWN)|Limited|Returned values only match QB64 key codes for 0-9 and uppercase A-Z at present. <br/>See [GXKeyDown](https://github.com/boxgaming/gx/wiki/GXKeyDown)|
|[_KeyHit](https://wiki.qb64.org/wiki/KEYHIT)|None|Always returns 0 - really only here for existing games that are using any keypress as an exit condition for the game loop.<br/>See [GXKeyDown](https://github.com/boxgaming/gx/wiki/GXKeyDown)|
|[_Limit](https://wiki.qb64.org/wiki/LIMIT)|Full||
|[_MouseButton](https://wiki.qb64.org/wiki/MOUSEINPUT)|Full||
|[_MouseInput](https://wiki.qb64.org/wiki/MOUSEINPUT)|Partial|Not currently detecting scroll wheel events.|
|[_MouseX](https://wiki.qb64.org/wiki/MOUSEX)|Full||
|[_MouseY](https://wiki.qb64.org/wiki/MOUSEY)|Full||
|[_NewImage](https://wiki.qb64.org/wiki/NEWIMAGE)|Limited|Only used presently for establishing custom screen sizes|
|[_Pi](https://wiki.qb64.org/wiki/PI)|Full||
|[_PrintString](https://wiki.qb64.org/wiki/PRINTSTRING)|Partial|Optional imageHandle parameter is not supported|
|[_PrintWidth](https://wiki.qb64.org/wiki/PRINTWIDTH)|Partial|Only monotype font 16 supported at present|
|[_Red](https://wiki.qb64.org/wiki/RED)|Partial|The optional imageHandle parameter is not supported|
|[_Red32](https://wiki.qb64.org/wiki/RED32)|Full||
|[_RGB](https://wiki.qb64.org/wiki/RGB)|Partial|The optional imageHandle parameter is not supported|
|[_RGB32](https://wiki.qb64.org/wiki/RGB32)|Full||
|[_Round](https://wiki.qb64.org/wiki/ROUND)|Full||
|[_ScreenExists](https://wiki.qb64.org/wiki/SCREENEXISTS)|Limited|Always returns true|
|[_Title](https://wiki.qb64.org/wiki/TITLE)|Full||
|[_Trim](https://wiki.qb64.org/wiki/TRIM)|Full||
|[_Width](https://wiki.qb64.org/wiki/WIDTH)|Full||
