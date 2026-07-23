The following table lists the QBasic and QB64 keywords that are currently supported by QBJS. This page will be updated as additional keyword support is added.
* [QBasic 4.5 Keywords](#qbasic-45-keywords)
* [QB64 Keywords](#qb64-keywords)
* [QBJS Keywords](#qbjs-keywords)
* [QBJS Standard Modules](#qbjs-standard-modules)
* _[QB64PE Keywords](#qb64pe-keywords)_

## QBasic 4.5 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[Abs](https://github.com/QB64Official/qb64/wiki/ABS)|Full||
|[Asc](https://github.com/QB64Official/qb64/wiki/ASC)|Full||
|[Atn](https://github.com/QB64Official/qb64/wiki/ATN)|Full||
|[Beep](https://github.com/QB64Official/qb64/wiki/BEEP)|Full||
|[Call](https://github.com/QB64Official/qb64/wiki/CALL)|Full||
|[ChDir](https://github.com/QB64Official/qb64/wiki/CHDIR)|Full||
|[CDbl](https://github.com/QB64Official/qb64/wiki/CDBL)|Full||
|[Chr$](https://github.com/QB64Official/qb64/wiki/CHR$)|Full||
|[CInt](https://github.com/QB64Official/qb64/wiki/CINT)|Full||
|[Circle](https://github.com/QB64Official/qb64/wiki/CIRCLE)|Full||
|[CLng](https://github.com/QB64Official/qb64/wiki/CLNG)|Full||
|[Close](https://github.com/QB64Official/qb64/wiki/CLOSE)|Full||
|[Cls](https://github.com/QB64Official/qb64/wiki/CLS)|Partial|No support for optional method parameter. Entire screen will be cleared regardless of selected method.|
|[CSng](https://github.com/QB64Official/qb64/wiki/CSNG)|Limited|This method only returns the original value with no transformation.|
|[Color](https://github.com/QB64Official/qb64/wiki/COLOR)|Partial|RGB colors only supported when created with one of the supported RGB functions. <br/>Legacy 256 color table supported regardless of screen mode.|
|[Command$](https://github.com/QB64Official/qb64/wiki/COMMAND$)|Limited|Always returns an empty string|
|[Common](https://github.com/QB64Official/qb64/wiki/COMMON)|Full||
|[Cos](https://github.com/QB64Official/qb64/wiki/COS)|Full||
|[CsrLin](https://github.com/QB64Official/qb64/wiki/CSRLIN)|Full||
|[CVD](https://github.com/QB64Official/qb64/wiki/CVD)|Full|_Available in 0.11.0_|
|[CVI](https://github.com/QB64Official/qb64/wiki/CVI)|Full||
|[CVL](https://github.com/QB64Official/qb64/wiki/CVL)|Full||
|[CVS](https://github.com/QB64Official/qb64/wiki/CVS)|Full|_Available in 0.11.0_|
|[Data](https://github.com/QB64Official/qb64/wiki/DATA)|Full||
|[Date$](https://github.com/QB64Official/qb64/wiki/DATE$)|Full||
|[Dim](https://github.com/QB64Official/qb64/wiki/DIM)|Full||
|[Draw](https://github.com/QB64Official/qb64/wiki/DRAW)|Full||
|[ReDim](https://github.com/QB64Official/qb64/wiki/REDIM)|Full||
|[Do...Loop](https://github.com/QB64Official/qb64/wiki/DO...LOOP)|Full||
|[End](https://github.com/QB64Official/qb64/wiki/END)|Partial|Optional return code parameter is ignored|
|[Environ](https://github.com/QB64Official/qb64/wiki/ENVIRON)|Limited|No-op. Included for compatibility
|[Environ$](https://github.com/QB64Official/qb64/wiki/ENVIRON$)|Limited|Always returns empty string "". Included for compatibility
|[EOF](https://github.com/QB64Official/qb64/wiki/EOF)|Full||
|[Error](https://github.com/QB64Official/qb64/wiki/ERROR)|Partial|Calling this method will trigger an error and halt execution. Unlike the QB/QB64 implementation, errors will be reported as "Unhandled Error #{errorNumber}" regardless of the error number passed to the method.
|[Exit](https://github.com/QB64Official/qb64/wiki/EXIT)|Partial|Support for Exit Select and Exit Case will be added in release 0.11.0|
|[Exp](https://github.com/QB64Official/qb64/wiki/EXP)|Full||
|[Files](https://github.com/QB64Official/qb64/wiki/FILES)|Full||
|[Fix](https://github.com/QB64Official/qb64/wiki/FIX)|Full||
|[For...Next](https://github.com/QB64Official/qb64/wiki/FOR...NEXT)|Full||
|[FreeFile](https://github.com/QB64Official/qb64/wiki/FREEFILE)|Full||
|[Function](https://github.com/QB64Official/qb64/wiki/FUNCTION)|Full||
|[Get](https://github.com/QB64Official/qb64/wiki/GET)|Full||
|[Hex$](https://github.com/QB64Official/qb64/wiki/HEX$)|Full||
|[If...Then](https://github.com/QB64Official/qb64/wiki/IF...THEN)|Partial|No support for "IF _(condition)_ GOTO"
|[InKey$](https://github.com/QB64Official/qb64/wiki/INKEY$)|Full||
|[Input](https://github.com/QB64Official/qb64/wiki/INPUT)|Full||
|[Input (file statement)](https://github.com/QB64Official/qb64/wiki/INPUT-(file-statement))|Full||
|[InStr](https://github.com/QB64Official/qb64/wiki/INSTR)|Full||
|[Int](https://github.com/QB64Official/qb64/wiki/INT)|Full||
|[Kill](https://github.com/QB64Official/qb64/wiki/KILL)|Full||
|[LBound](https://github.com/QB64Official/qb64/wiki/LBOUND)|Full||
|[LCase$](https://github.com/QB64Official/qb64/wiki/LCASE$)|Full||
|[Left$](https://github.com/QB64Official/qb64/wiki/LEFT$)|Full||
|[Len](https://github.com/QB64Official/qb64/wiki/LEN)|Full||
|[Let](https://github.com/QB64Official/qb64/wiki/LET)|Full||
|[Line](https://github.com/QB64Official/qb64/wiki/LINE)|Full||
|[Line Input](https://github.com/QB64Official/qb64/wiki/LINE-INPUT)|Full||
|[Line Input (file statement)](https://github.com/QB64Official/qb64/wiki/LINE-INPUT-(file-statement))|Full||
|[Loc](https://github.com/QB64Official/qb64/wiki/LOC)|Partial|Returns the present file byte position. No COM usage is supported.
|[Locate](https://github.com/QB64Official/qb64/wiki/LOCATE)|Full||
|[LOF](https://github.com/QB64Official/qb64/wiki/LOF)|Full||
|[Log](https://github.com/QB64Official/qb64/wiki/LOG)|Full||
|[LTrim$](https://github.com/QB64Official/qb64/wiki/LTRIM$)|Full||
|[Mid$ (function)](https://github.com/QB64Official/qb64/wiki/MID$)|Full||
|[Mid$ (statement)](https://github.com/QB64Official/qb64/wiki/MID$-(statement))|Full||
|[MkDir](https://github.com/QB64Official/qb64/wiki/MKDIR)|Full||
|[MKD$](https://github.com/QB64Official/qb64/wiki/MKD$)|Full|_Available in 0.11.0_|
|[MKI$](https://github.com/QB64Official/qb64/wiki/MKI$)|Full||
|[MKL$](https://github.com/QB64Official/qb64/wiki/MKL$)|Full||
|[MKS$](https://github.com/QB64Official/qb64/wiki/MKS$)|Full|_Available in 0.11.0_|
|[Name](https://github.com/QB64Official/qb64/wiki/NAME)|Full||
|[Oct$](https://github.com/QB64Official/qb64/wiki/OCT$)|Full||
|[Open](https://github.com/QB64Official/qb64/wiki/OPEN)|Full||
|[Paint](https://github.com/QB64Official/qb64/wiki/PAINT)|Partial|Tiling patterns are not currently supported for the fillColor parameter|
|[Play](https://github.com/QB64Official/qb64/wiki/PLAY)|Full||
|[Point](https://github.com/QB64Official/qb64/wiki/POINT)|Full||
|[Pos](https://github.com/QB64Official/qb64/wiki/POS)|Full||
|[PReset](https://github.com/QB64Official/qb64/wiki/PRESET)|Full||
|[Print](https://github.com/QB64Official/qb64/wiki/PRINT)|Full||
|[Print (file statement)](https://github.com/QB64Official/qb64/wiki/PRINT-(file-statement))|Full||
|[Print Using (statement)](https://github.com/QB64Official/qb64/wiki/PRINT-USING)|Full||
|[PRINT Using (file statement)](https://github.com/QB64Official/qb64/wiki/PRINT-USING-(file-statement))|Full||
|[PSet](https://github.com/QB64Official/qb64/wiki/PSET)|Full||
|[Put](https://github.com/QB64Official/qb64/wiki/PUT)|Full||
|[Randomize](https://github.com/QB64Official/qb64/wiki/RANDOMIZE)|Full||
|[Read](https://github.com/QB64Official/qb64/wiki/READ)|Full||
|[Restore](https://github.com/QB64Official/qb64/wiki/RESTORE)|Full||
|[Rem](https://github.com/QB64Official/qb64/wiki/REM)|Full||
|[Right$](https://github.com/QB64Official/qb64/wiki/RIGHT$)|Full||
|[RmDir](https://github.com/QB64Official/qb64/wiki/RMDIR)|Full||
|[RTrim$](https://github.com/QB64Official/qb64/wiki/RTRIM$)|Full||
|[Rnd](https://github.com/QB64Official/qb64/wiki/RND)|Partial||
|[Screen](https://github.com/QB64Official/qb64/wiki/SCREEN)|Partial|Optional active_page and visual_page parameters are not supported.|
|[Shared](https://github.com/QB64Official/qb64/wiki/SHARED)|Partial|Declaration of shared variables in the main module when used in combination with DIM is supported.  Declaring shared variables inside SUBs or FUNCTIONs (without DIM) is supported for syntax compatibility. However, because implicit variable declaration is not yet supported, shared variables must be declared in the main module.
|[Seek](https://github.com/QB64Official/qb64/wiki/SEEK)|Full||
|[Select Case](https://github.com/QB64Official/qb64/wiki/SELECT_CASE)|Partial|No support currently for "SELECT EVERYCASE" or "CASE [lowerValue] TO [upperValue]. Support for these will be added in release 0.11.0.|
|[Sound](https://github.com/QB64Official/qb64/wiki/SOUND)|Full|In addition to the required frequency and duration parameters, the following option parameters are also available:<br>  ```SOUND frequency, duration, shape, decay, gain```<br>shape - the sound waveform to use. Valid options are: "square", "sine", "sawtooth", and "triangle"<br>decay - the rate at which the sound fades to silence. Valid values are in the range 0.0-1.0.<br>gain - |
|[Space$](https://github.com/QB64Official/qb64/wiki/SPACE)|Full||
|[Static](https://github.com/QB64Official/qb64/wiki/STATIC)|Partial|Static variable declarations within SUBs and FUNCTIONs are supported. At present using the STATIC keyword after a function or sub definition to force all variables to be static is not supported.
|[String$](https://github.com/QB64Official/qb64/wiki/STRING$)|Full||
|[Sgn](https://github.com/QB64Official/qb64/wiki/SGN)|Full||
|[Sin](https://github.com/QB64Official/qb64/wiki/SIN)|Full||
|[Sleep](https://github.com/QB64Official/qb64/wiki/SLEEP)|Full||
|[Sqr](https://github.com/QB64Official/qb64/wiki/SQR)|Full||
|[Str$](https://github.com/QB64Official/qb64/wiki/STR$)|Full||
|[Sub](https://github.com/QB64Official/qb64/wiki/SUB)|Full||
|[Swap](https://github.com/QB64Official/qb64/wiki/SWAP)|Full||
|[System](https://github.com/QB64Official/qb64/wiki/SYSTEM)|Partial|Optional return code parameter is ignored|
|[Tan](https://github.com/QB64Official/qb64/wiki/TAN)|Full||
|[Time$](https://github.com/QB64Official/qb64/wiki/TIME$)|Full||
|[Timer](https://github.com/QB64Official/qb64/wiki/TIMER)|Partial|Not currently supporting the optional accuracy parameter.|
|[UBound](https://github.com/QB64Official/qb64/wiki/UBOUND)|Full||
|[UCase$](https://github.com/QB64Official/qb64/wiki/UCASE$)|Full||
|[Val](https://github.com/QB64Official/qb64/wiki/VAL)|Partial|Optional second type parameter is ignored|
|[VarPtr$](https://github.com/QB64Official/qb64/wiki/VARPTR$)|Full||
|[While...WEnd](https://github.com/QB64Official/qb64/wiki/WHILE...WEND)|Full||
|[Window](https://github.com/QB64Official/qb64/wiki/WINDOW)|Full||
|[Write](https://github.com/QB64Official/qb64/wiki/WRITE)|Full||
|[Write (file statement)](https://github.com/QB64Official/qb64/wiki/WRITE-(file-statement))|Full||

## QB64 Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[_Acos](https://github.com/QB64Official/qb64/wiki/_ACOS)|Full||
|[_Acosh](https://github.com/QB64Official/qb64/wiki/_ACOSH)|Full||
|[_Alpha](https://github.com/QB64Official/qb64/wiki/_ALPHA)|Partial|Optional imageHandle parameter is not supported|
|[_Alpha32](https://github.com/QB64Official/qb64/wiki/_ALPHA32)|Full||
|_Arccot|Full|_Undocumented QB64 keyword_|
|_Arccsc|Full|_Undocumented QB64 keyword_|
|_Arcsec|Full|_Undocumented QB64 keyword_|
|[_Asin](https://github.com/QB64Official/qb64/wiki/_ASIN)|Full||
|[_Asinh](https://github.com/QB64Official/qb64/wiki/_ASINH)|Full||
|[_Atan2](https://github.com/QB64Official/qb64/wiki/_ATAN2)|Full||
|[_Atanh](https://github.com/QB64Official/qb64/wiki/_ATANH)|Full||
|[_AutoDisplay](https://github.com/QB64Official/qb64/wiki/_AUTODISPLAY)|Limited|Always returns true (-1). <br/>QBJS display refresh is always handled automatically. This method is included for compatibility.|
|[_BackgroundColor](https://github.com/QB64Official/qb64/wiki/_BACKGROUNDCOLOR)|Full||
|[_Blue](https://github.com/QB64Official/qb64/wiki/_BLUE)|Partial|Optional imageHandle parameter is not supported|
|[_Blue32](https://github.com/QB64Official/qb64/wiki/_BLUE32)|Full||
|[_Capslock](https://github.com/QB64Official/qb64/wiki/_CAPSLOCK-(function))|Partial|Statement version not supported as browser security prevents changing the button state.
|[_Ceil](https://github.com/QB64Official/qb64/wiki/_CEIL)|Full||
|[_Clipboard$ (function)](https://github.com/QB64Official/qb64/wiki/_CLIPBOARD$)|Full||
|[_Clipboard$ (statement)](https://github.com/QB64Official/qb64/wiki/_CLIPBOARD$-(statement))|Full||
|[_ClipboardImage (function)](https://github.com/QB64Official/qb64/wiki/_CLIPBOARDIMAGE-(function))|Full||
|[_ClipboardImage (statement)](https://github.com/QB64Official/qb64/wiki/_CLIPBOARDIMAGE)|Full||
|[_CommandCount](https://github.com/QB64Official/qb64/wiki/_COMMANDCOUNT)|Limited|Always returns 0. Included for compatibility.
|[_Continue](https://github.com/QB64Official/qb64/wiki/_CONTINUE)|Full||
|[_Cosh](https://github.com/QB64Official/qb64/wiki/_COSH)|Full||
|_Cot|Full|_Undocumented QB64 keyword_|
|[_Coth](https://github.com/QB64Official/qb64/wiki/_COTH)|Full||
|[_CopyImage](https://github.com/QB64Official/qb64/wiki/_COPYIMAGE)|Full||
|_Csc|Full|_Undocumented QB64 keyword_|
|[_Csch](https://github.com/QB64Official/qb64/wiki/_CSCH)|Full||
|[_CWD$](https://github.com/QB64Official/qb64/wiki/_CWD$)|Full||
|[_D2G](https://github.com/QB64Official/qb64/wiki/_D2G)|Full||
|[_D2R](https://github.com/QB64Official/qb64/wiki/_D2R)|Full||
|[_DefaultColor](https://github.com/QB64Official/qb64/wiki/_DEFAULTCOLOR)|Partial|Optional imageHandle parameter is not supported|
|[_Deflate$](https://github.com/QB64Official/qb64/wiki/_DEFLATE$)|Full|
|[_Delay](https://github.com/QB64Official/qb64/wiki/_DELAY)|Full||
|[_DesktopHeight](https://github.com/QB64Official/qb64/wiki/_DESKTOPHEIGHT)|Full||
|[_DesktopWidth](https://github.com/QB64Official/qb64/wiki/_DESKTOPWIDTH)|Full||
|[_Dest](https://github.com/QB64Official/qb64/wiki/_DEST)|Full||
|[_Dir$](https://github.com/QB64Official/qb64/wiki/_DIR$)|Limited|Always returns "./".  Included for compatibility.
|[_DirExists](https://github.com/QB64Official/qb64/wiki/_DIREXISTS)|Full||
|[_Display](https://github.com/QB64Official/qb64/wiki/_DISPLAY)|Limited|Sub version of this method has no effect.  Function always returns 0. <br/>QBJS display refresh is handled automatically.  This method is included for compatibility.|
|[_Echo](https://github.com/QB64Official/qb64/wiki/_ECHO)|Partial|Messages passed to this method will be displayed in the browser's debug console. This is equivalent to calling ```console.log("message text");``` in Javascript
|[_EnvironCount](https://github.com/QB64Official/qb64/wiki/_ENVIRONCOUNT)|Limited|Always returns 0.  Included for compatibility.
|[_FileExists](https://github.com/QB64Official/qb64/wiki/_FILEEXISTS)|Full||
|[_Font](https://github.com/QB64Official/qb64/wiki/_FONT)|Partial|Optional imageHandle parameter is not supported|
|[_FontHeight](https://github.com/QB64Official/qb64/wiki/_FONTHEIGHT)|Full||
|[_FontWidth](https://github.com/QB64Official/qb64/wiki/_FONTWIDTH)|Full||
|[_FreeFont](https://github.com/QB64Official/qb64/wiki/_FREEFONT)|Full||
|[_FreeImage](https://github.com/QB64Official/qb64/wiki/_FREEIMAGE)|Full||
|[_FullScreen](https://github.com/QB64Official/qb64/wiki/_FULLSCREEN)|Partial|At present _STRETCH and _SQUAREPIXELS keywords are ignored.|
|[_G2D](https://github.com/QB64Official/qb64/wiki/_G2D)|Full||
|[_G2R](https://github.com/QB64Official/qb64/wiki/_G2R)|Full||
|[_Green](https://github.com/QB64Official/qb64/wiki/_GREEN)|Partial|Optional imageHandle parameter is not supported|
|[_Green32](https://github.com/QB64Official/qb64/wiki/_GREEN32)|Full||
|[_Height](https://github.com/QB64Official/qb64/wiki/_HEIGHT)|Full||
|[_Hypot](https://github.com/QB64Official/qb64/wiki/_HYPOT)|Full||
|[$Include](https://github.com/QB64Official/qb64/wiki/$include)|Full|_Available in 0.11.0_|
|[_Inflate$](https://github.com/QB64Official/qb64/wiki/_INFLATE$)|Full|
|[_InStrRev](https://github.com/QB64Official/qb64/wiki/_INSTRREV)|Full||
|[_KeyClear](https://github.com/QB64Official/qb64/wiki/_KEYCLEAR)|Partial|Option 3 has no effect for buffer parameter as there is no support for INP(&H60) buffer.|
|[_KeyDown](https://github.com/QB64Official/qb64/wiki/_KEYDOWN)|Full||
|[_KeyHit](https://github.com/QB64Official/qb64/wiki/_KEYHIT)|Full||
|[_Limit](https://github.com/QB64Official/qb64/wiki/_LIMIT)|Full||
|[_LoadFont](https://github.com/QB64Official/qb64/wiki/_LOADFONT)|Partial|Optional style parameter is not supported|
|[_LoadImage](https://github.com/QB64Official/qb64/wiki/_LOADIMAGE)|Full||
|[_MouseButton](https://github.com/QB64Official/qb64/wiki/_MOUSEINPUT)|Full||
|[_MouseHide](https://github.com/QB64Official/qb64/wiki/_MOUSEHIDE)|Full||
|[_MouseInput](https://github.com/QB64Official/qb64/wiki/_MOUSEINPUT)|Full||
|[_MouseShow](https://github.com/QB64Official/qb64/wiki/_MOUSESHOW)|Full|In addition to the cursorShape options from QB64, the following cursor shape options are also available: "PROGRESS", "WAIT", "MOVE", "NOT_ALLOWED", "GRAB", "GRABBING", "ZOOM_IN", "ZOOM_OUT"|
|[_MouseWheel](https://github.com/QB64Official/qb64/wiki/_MOUSEWHEEL)|Full||
|[_MouseX](https://github.com/QB64Official/qb64/wiki/_MOUSEX)|Full||
|[_MouseY](https://github.com/QB64Official/qb64/wiki/_MOUSEY)|Full||
|[_NewImage](https://github.com/QB64Official/qb64/wiki/_NEWIMAGE)|Full||
|[_Numlock](https://github.com/QB64Official/qb64/wiki/_NUMLOCK-(function))|Partial|Statement version not supported as browser security prevents changing the button state.
|[_OS$](https://github.com/QB64Official/qb64/wiki/_OS$)|Full|Returns WEB as the OS and the name of the browser instead of the compiler bit format (e.g. [WEB][CHROME])|
|[_Pi](https://github.com/QB64Official/qb64/wiki/_PI)|Full||
|[_PrintMode](https://github.com/QB64Official/qb64/wiki/_PRINTMODE)|Partial|Optional imageHandle parameter is not supported|
|[_PrintString](https://github.com/QB64Official/qb64/wiki/_PRINTSTRING)|Partial|Optional imageHandle parameter is not supported|
|[_PrintWidth](https://github.com/QB64Official/qb64/wiki/_PRINTWIDTH)|Full||
|[_PutImage](https://github.com/QB64Official/qb64/wiki/_PUTIMAGE)|Partial|Images are not reversed when dx2 and dy2 are greater than dx1 and dy1.|
|[_R2D](https://github.com/QB64Official/qb64/wiki/_R2D)|Full||
|[_Red](https://github.com/QB64Official/qb64/wiki/_RED)|Partial|The optional imageHandle parameter is not supported|
|[_Red32](https://github.com/QB64Official/qb64/wiki/_RED32)|Full||
|[_Resize](https://github.com/QB64Official/qb64/wiki/_RESIZE)|Full||
|[_ResizeHeight](https://github.com/QB64Official/qb64/wiki/_RESIZEHEIGHT)|Full||
|[_ResizeWidth](https://github.com/QB64Official/qb64/wiki/_RESIZEWIDTH)|Full||
|[_R2G](https://github.com/QB64Official/qb64/wiki/_R2G)|Full||
|[_ReadBit](https://github.com/QB64Official/qb64/wiki/_READBIT)|Full||
|[_ResetBit](https://github.com/QB64Official/qb64/wiki/_RESETBIT)|Full||
|[_RGB](https://github.com/QB64Official/qb64/wiki/_RGB)|Partial|The optional imageHandle parameter is not supported|
|[_RGBA](https://github.com/QB64Official/qb64/wiki/_RGBA)|Partial|The optional imageHandle parameter is not supported|
|[_RGB32](https://github.com/QB64Official/qb64/wiki/_RGB32)|Full||
|[_RGBA32](https://github.com/QB64Official/qb64/wiki/_RGBA32)|Full||
|[_Round](https://github.com/QB64Official/qb64/wiki/_ROUND)|Full||
|[_ScreenExists](https://github.com/QB64Official/qb64/wiki/_SCREENEXISTS)|Limited|Always returns true|
|[_ScrollLock](https://github.com/QB64Official/qb64/wiki/_SCROLLLOCK-(function))|Partial|Statement version not supported as browser security prevents changing the button state.
|[_ScreenMove](https://github.com/QB64Official/qb64/wiki/_SCREENMOVE)|Limited|No-op. Included for compatibility.
|[_ScreenX](https://github.com/QB64Official/qb64/wiki/_SCREENX)|Full||
|[_ScreenY](https://github.com/QB64Official/qb64/wiki/_SCREENY)|Full||
|_Sec|Full|_Undocumented QB64 keyword_|
|_Sech|Full|_Undocumented QB64 keyword_|
|[_SetBit](https://github.com/QB64Official/qb64/wiki/_SETBIT)|Full||
|[_Shl](https://github.com/QB64Official/qb64/wiki/_SHL)|Full||
|[_Shr](https://github.com/QB64Official/qb64/wiki/_SHR)|Full||
|[_Sinh](https://github.com/QB64Official/qb64/wiki/_SINH)|Full||
|[_SndClose](https://github.com/QB64Official/qb64/wiki/_SNDCLOSE)|Full||
|[_SndLoop](https://github.com/QB64Official/qb64/wiki/_SNDLOOP)|Full||
|[_SndOpen](https://github.com/QB64Official/qb64/wiki/_SNDOPEN)|Full||
|[_SndPause](https://github.com/QB64Official/qb64/wiki/_SNDPAUSE)|Full||
|[_SndPlay](https://github.com/QB64Official/qb64/wiki/_SNDPLAY)|Full||
|[_SndStop](https://github.com/QB64Official/qb64/wiki/_SNDSTOP)|Full||
|[_SndVol](https://github.com/QB64Official/qb64/wiki/_SNDVOL)|Full||
|[_Source](https://github.com/QB64Official/qb64/wiki/_SOURCE)|Full||
|[_StartDir](https://github.com/QB64Official/qb64/wiki/_STARTDIR)|Full||
|[_StrCmp](https://github.com/QB64Official/qb64/wiki/_STRCMP)|Full||
|[_StriCmp](https://github.com/QB64Official/qb64/wiki/_STRICMP)|Full||
|[_Tanh](https://github.com/QB64Official/qb64/wiki/_TANH)|Full||
|[_Title](https://github.com/QB64Official/qb64/wiki/_TITLE)|Full||
|[_Title$](https://github.com/QB64Official/qb64/wiki/_TITLE$)|Full||
|[_ToggleBit](https://github.com/QB64Official/qb64/wiki/_TOGGLEBIT)|Full||
|[_Trim](https://github.com/QB64Official/qb64/wiki/_TRIM)|Full||
|[_Width](https://github.com/QB64Official/qb64/wiki/_WIDTH)|Full||

## QBJS Keywords
|Keyword|Description|
|-------|-----------|
|[Export](Export)|Specifies a Sub, Function or Const that will be accessible in an exported module.|
|[Import](Import)|Imports an external module for use in the calling program.|
|[IncludeJS](IncludeJS)|Includes a javascript library for use by the current program.|

## QBJS Standard Modules
In an effort to provide the ability for the language to grow in a scalable, modular manner beyond the original QBasic and QB64 built-in keywords, QBJS has introduced the concept of importable modules.  The bulk of features added beyond the original core keywords will be provided as standard, optional library modules which can be imported as needed.

|Library                              |Import Path           |Description|Availability|
|-------------------------------------|----------------------|-----------|------------|
|[2D Graphics](#2d-graphics)          |lib/graphics/2d.bas   |Provides extended 2D graphics functionality.
|[FileSystem](#filesystem)            |lib/io/fs.bas         |Extended functionality for input/output related to the virtual filesystem.
|[Array Utilities](#array-utilities)  |lib/lang/array.bas    |Provides extended functionality for interacting with native JavaScript arrays.|_0.11.0_
|[Object&nbsp;Utilities](#object-utilities)|lib/lang/object.bas   |Provides extended functionality for interacting with JavaScript objects.|_0.11.0_
|[String Utilities](#string-utilities)|lib/lang/string.bas   |Provides extended common string utility methods.
|[System Library](#system-library)    |lib/lang/system.bas   |Provides low-level system access.|_0.11.0_
|[Unit Testing](#unit-testing)        |<span style="white-space: nowrap;">lib/test/unit-test.bas</span>|Provides methods for creating unit tests.|_0.11.0_
|[Console](#console)                  |lib/web/console.bas   |Provides access to the console output.
|[Dom](#dom)                          |lib/web/dom.bas       |Provides access to the current web page's document object model.
|[Storage](#storage)                  |lib/web/storage.bas   |Provides access to the browser local and session storage.

### 2D Graphics
Provides extended 2D graphics functionality.
```qbasic
Import G2D From "lib/graphics/2d.bas"
```  
|Keyword|Description|
|-------|-----------|
|[G2D.Bezier](G2D.Bezier)|Draws a bezier curve.|
|[G2D.Curve](G2D.Curve)|Draws a quadratic curve.|
|[G2D.Ellipse](G2D.Ellipse)|Draws an ellipse.|
|[G2D.FillCircle](G2D.FillCircle)|Draws a filled circle.|
|[G2D.FillRoundRect](G2D.FillRoundRect)|Draws a filled rectangle with rounded corners.|
|[G2D.FillTriangle](G2D.FillTriangle)|Draws a filled triangle.|
|[G2D.InvertRect](G2D.InvertRect)|Inverts the colors of a specified rectangle.|
|[G2D.LineCap](G2D.LineCap)|Gets or sets the current line cap style.|
|[G2D.LineDash](G2D.LineDash)|Sets a dashed style for line drawing methods.|
|[G2D.LineDashOff](G2D.LineDashOff)|Turns off the dashed line style for subsequent drawing methods.|
|[G2D.LineWidth](G2D.LineWidth)|Gets or sets the current line width.|
|[G2D.RotoZoom](G2D.RotoZoom)|Rotates and zooms an image.|
|[G2D.RoundRect](G2D.RoundRect)|Draws a rectangle with rounded corners.|
|[G2D.SaveImage](G2D.SaveImage)|Saves an image to the virtual filesystem in PNG format.|
|[G2D.Shadow](G2D.Shadow)|Applies a shadow effect to subsequent drawing methods.|
|[G2D.ShadowOff](G2D.ShadowOff)|Turns off the shadow effect for subsequent drawing methods.|

### FileSystem
Extended functionality for input/output related to the virtual filesystem.
```qbasic
Import FS From "lib/io/fs.bas"
```  
|Keyword|Description|Availability|
|-------|-----------|------------|
|[FS.DownloadFile](FS.DownloadFile)|Downloads a file from the virtual file system.|
|[FS.GetFilename](FS.GetFilename)|Returns the filename portion of a file path.|_0.11.0_
|[FS.GetParentPath](FS.GetParentPath)|Returns the parent directory portion of a file path.|_0.11.0_
|[FS.ListDirectory](FS.ListDirectory)|Lists the contents of a directory in the virtual file system.|
|[FS.ReadText](FS.ReadText)|Returns the full contents of a text file as a string.|_0.11.0_
|[FS.UploadFile](FS.UploadFile)|Upload a file to the virtual file system.|
|[FS.WriteText](FS.WriteText)|Writes a string of text to a given file.|_0.11.0_

### Array Utilities
Provides extended functionality for interacting with native JavaScript arrays.  
_Available in release 0.11.0_
```qbasic
Import JSArray From "lib/lang/array.bas"
```
|Keyword|Description|Availibility|
|-------|-----------|------------|
|[JSArray.Add](JSArray.Add)                |Adds the specified element(s) to the end of an array.|_0.11.0_
|[JSArray.At](JSArray.At)                  |Takes an integer value and returns the item at that index, allowing for positive and negative integers. Negative integers count back from the last item in the array.|_0.11.0_
|[JSArray.Clear](JSArray.Clear)            |Removes all values from a given array.|_0.11.0_
|[JSArray.Concat](JSArray.Concat)          |Concatenates one or more variables and/or arrays into a new array.|_0.11.0_
|[JSArray.Create](JSArray.Create)          |Creates a new array.|_0.11.0_
|[JSArray.Every](JSArray.Every)            |Returns false if it finds an element in the array that does not satisfy the provided testing function. Otherwise, it returns true.|_0.11.0_
|[JSArray.Fill](JSArray.Fill)              |Changes all elements within a range of indices in an array to a static value. It returns the modified array.|_0.11.0_
|[JSArray.Filter](JSArray.Filter)          |Creates a copy of a portion of a given array, filtered down to just the elements from the given array that pass the test implemented by the provided function.|_0.11.0_
|[JSArray.IndexOf](JSArray.IndexOf)        |Returns the first index at which a given element can be found in the array|_0.11.0_
|[JSArray.Insert](JSArray.Insert)          |Inserts items(s) into an array at a specified index location.|_0.11.0_
|[JSArray.IsJSArray](JSArray.IsJSArray)    |Detects whether the specified variable is a native JavaScript array.|_0.11.0_
|[JSArray.IsQBArray](JSArray.IsQBArray)    |Detects whether the specified variable is a QBasic array.|_0.11.0_
|[JSArray.Item](JSArray.Item)              |Returns the value of an array at the specified index.|_0.11.0_
|[JSArray.Join](JSArray.Join)              |Returns a new string by concatenating all of the elements the specified array, separated by commas or a specified separator string.|_0.11.0_
|[JSArray.LastIndexOf](JSArray.LastIndexOf)|Returns the last index at which a given element can be found in the array|_0.11.0_
|[JSArray.Length](JSArray.Length)          |Returns the number of elements in a given array.|_0.11.0_
|[JSArray.Pop](JSArray.Pop)                |Removes the last element from an array and returns that element. |_0.11.0_
|[JSArray.Push](JSArray.Push)              |Adds the specified element(s) to the end of an array.|_0.11.0_
|[JSArray.Reduce](JSArray.Reduce)          |Executes a user-supplied "reducer" callback function on each element of the array, in order, passing in the return value from the calculation on the preceding element. The final result of running the reducer across all elements of the array is a single value.|_0.11.0_
|[JSArray.ReduceRight](JSArray.ReduceRight)|Applies a function against an accumulator and each value of the array (from right-to-left) to reduce it to a single value.|_0.11.0_
|[JSArray.Remove](JSArray.Remove)          |Removes one or more elements from an array at a specified index location.|_0.11.0_
|[JSArray.Reverse](JSArray.Reverse)        |Reverses the order of the elements in an array.|_0.11.0_
|[JSArray.Shift](JSArray.Shift)            |Removes the first element from an array and returns that element.|_0.11.0_
|[JSArray.Slice](JSArray.Slice)            |Returns a copy of a portion of an array into a new array object selected from a specified starting and ending index.|_0.11.0_
|[JSArray.Sort](JSArray.Sort)              |Sorts the elements of an array.|_0.11.0_
|[JSArray.Splice](JSArray.Splice)          |Changes the contents of an array by removing or replacing existing elements and/or adding new elements in place.|_0.11.0_
|[JSArray.Unshift](JSArray.Unshift)        |Adds the specified element(s) to the beginning of an array.|_0.11.0_
|[JSArray.ToQBArray](JSArray.ToQBArray)    |Detects whether the specified variable is a QBasic array.|_0.11.0_

### Object Utilities
Provides extended functionality for interacting with JavaScript objects.  
_Available in release 0.11.0_
```qbasic
Import Obj From "lib/lang/object.bas"
```
|Keyword|Description|Availibility|
|-------|-----------|------------|
|[Obj.Assign](Obj.Assign)                |Copies all properties from a source object to a target object.|_0.11.0_
|[Obj.GetProperty](Obj.GetProperty)      |Returns the value of an object's property by name.|_0.11.0_
|[Obj.HasProperty](Obj.HasProperty)      |Returns true (-1) if an object has a given property, or false (0) if otherwise.|_0.11.0_
|[Obj.Keys](Obj.Keys)                    |Returns an array of a given object's property names.|_0.11.0_
|[Obj.SetProperty](Obj.SetProperty)      |Sets the value of an object's property by name.|_0.11.0_
|[Obj.RemoveProperty](Obj.RemoveProperty)|Removes a property by name from a given object. |_0.11.0_


### String Utilities
Provides extended common string utility methods.  
```qbasic
Import String From "lib/lang/string.bas"
```
|Keyword|Description|Availibility|
|-------|-----------|------------|
|[String.EndsWith](String.EndsWith)|Determines whether a string ends with the characters of this string, returning true (-1) or false (0) as appropriate.|
|[String.FormatUsing](String.FormatUsing)|Formats a string using the same format pattern as the PRINT USING keyword.|_0.11.0_
|[String.Includes](String.Includes)|Performs a case-sensitive search to determine whether a given string may be found within this string, returning true (-1) or false (0) as appropriate.|
|[String.Match](String.Match)|Retrieves the result of matching this string against a regular expression. Results are returned as an array of strings.|
|[String.PadEnd](String.PadEnd)|Pads a string with a given string (repeated and/or truncated, if needed) so that the resulting string has a given length. The padding is applied from the end of this string.|
|[String.PadStart](String.PadStart)|Pads a string with a given string (repeated and/or truncated, if needed) so that the resulting string has a given length. The padding is applied from the start of this string.|
|[String.Replace](String.Replace)|Returns a new string with all matches of a pattern replaced by a replacement. The pattern can be a string or a regular expression.|
|[String.Search](String.Search)|Executes a search for a match between a regular expression and this string, returning the index of the first match in the string, or 0 if no match was found.|
|[String.Split](String.Split)|Takes a pattern and divides this string into an ordered list of substrings by searching for the pattern, puts these substrings into an array, and returns the array.|
|[String.StartsWith](String.StartsWith)|Determines whether a string starts with the characters of this string, returning true (-1) or false (0) as appropriate.|
|[String.TrimEnd](String.TrimEnd)|Removes whitespace from the end of this string and returns a new string, without modifying the original string.|
|[String.TrimStart](String.TrimStart)|Removes whitespace from the beginning of this string and returns a new string, without modifying the original string.|

### System Library
Provides low-level system access.  
_Available in release 0.11.0_
```qbasic
Import Sys From "lib/lang/system.bas"
```
|Keyword|Description|Availibility|
|-------|-----------|------------|
|[Sys.Await](Sys.Await)              |Calls a native asynchronous JavaScript function and waits for the return.|_0.11.0_
|[Sys.Call](Sys.Call)                |Calls a native JavaScript function.|_0.11.0_
|[Sys.Construct](Sys.Construct)      |Creates a new instance of a native JavaScript type.|_0.11.0_
|[Sys.IsRunning](Sys.IsRunning)      |Returns true (-1) or false (0) depending on whether the main program execution is still active.|_0.11.0_
|[Sys.SetTimeout](Sys.SetTimeout)    |Sets a timer which executes a function or sub once the timer expires.|_0.11.0_
|[Sys.TypeOf](Sys.TypeOf)            |Returns a string indicating the type of the specified variable's value.|_0.11.0_
|[Sys.TimeInMillis](Sys.TimeInMillis)|Returns the current time in milliseconds since the Unix epoch (January 1, 1970).|_0.11.0_
|[Sys.ToFloat](Sys.ToFloat)          |Converts a value to a floating-point number.|_0.11.0_
|[Sys.ToInteger](Sys.ToInteger)      |Converts a value to an integer number.|_0.11.0_
|[Sys.ToBoolean](Sys.ToBoolean)      |Converts a value to a QBasic-style boolean, -1 for true, 0 for false.|_0.11.0_
|[Sys.ToString](Sys.ToString)        |Converts a value to a string.|_0.11.0_

### Unit Testing
Provides methods for creating unit tests.  
_Available in release 0.11.0_
```qbasic
Import UT From "lib/test/unit-test.bas"
```
|Keyword|Description|Availibility|
|-------|-----------|------------|
|[UT.AssertEquals](UT.AssertEquals)|Used to verify that two values are equal.|_0.11.0_
|[UT.AssertTrue](UT.AssertTrue)    |Used to verify that a given condition is true.|_0.11.0_
|[UT.AssertFalse](UT.AssertFalse)  |Used to verify that a given condition is false.|_0.11.0_

### Console
Provides access to the console output.
```qbasic
Import Console From "lib/web/console.bas"
```  
|Keyword|Description|
|-------|-----------|
|[Console.Echo](Console.Echo)|Prints a message to the console.|
|[Console.Log](Console.Log)|Logs a message to the console. The log level and current program source line will prefix the written log message.|
|[Console.LogLevel](Console.LogLevel)|Gets or sets the current console log level.|

### Dom
Provides access to the current web page's document object model.
```qbasic
Import Dom From "lib/web/dom.bas"
```  
|Keyword|Description|Availability|
|-------|-----------|------------|
|[Dom.Add](Dom.Add)|Adds an existing html element to a new parent element.|
|[Dom.Alert](Dom.Alert)|Instructs the browser to display a dialog with an optional message, and to wait until the user dismisses the dialog.|
|[Dom.Confirm](Dom.Confirm)|Instructs the browser to display a dialog with an optional message, and to wait until the user either confirms or cancels the dialog.|
|[Dom.Container](Dom.Container)|Returns the outermost containing html element for the QBJS application.|
|[Dom.Create](Dom.Create)|Creates a new html element and adds it to the current page.|
|[Dom.DialogClose](Dom.DialogClose)|Closes the specified dialog element.|_0.11.0_
|[Dom.DialogShow](Dom.DialogShow)|Displays the specified dialog element as a non-modal dialog.|_0.11.0_
|[Dom.DialogShowModal](Dom.DialogShowModal)|Displays the specified dialog element as a modal dialog, over the top of any other dialogs or elements that might be visible.|_0.11.0_
|[Dom.Document](Dom.Document)|Returns the browser window.document object.|_0.11.0_
|[Dom.Event](Dom.Event)|Registers an event handler method that will be triggered when the specified event is fired.|
|[Dom.Focus](Dom.Focus)|Sets the input focus to a specified element.|_0.11.0_
|[Dom.Get](Dom.Get)|Returns an html element for a specified id.|
|[Dom.GetAttribute](Dom.GetAttribute)|Retrieves the value of an HTML DOM element's attribute by name.|_0.11.0_
|[Dom.GetAttributeNames](Dom.GetAttributeNames)|Returns an array containing the names of all of a specified HTML DOM element's attributes.|_0.11.0_
|[Dom.GetElementsByClassName](Dom.GetElementsByClassName)|Returns an array containing all of the HTML DOM elements which have a given class name.|_0.11.0_
|[Dom.GetImage](Dom.GetImage)|Returns the html canvas element associated with a QB image.|
|[Dom.HasFocus](Dom.HasFocus)|Returns true (-1) if the specified element has the input focus, otherwise returns false (0).|_0.11.0_
|[Dom.Remove](Dom.Remove)|Removes an html element from the page.|
|[Dom.RequestAnimationFrame](Dom.RequestAnimationFrame)|requests the browser to call a user-supplied callback function before the next repaint.|_0.11.0_
|[Dom.RequestFullscreen](Dom.RequestFullscreen)|Requests the browser to display a specified element in fullscreen mode.|_0.11.0_
|[Dom.SelectAll](Dom.SelectAll)|Selects all text in a specified input or textarea element.|_0.11.0_
|[Dom.SetAttribute](Dom.SetAttribute)|Sets the value of an HTML DOM element's attribute by name.|_0.11.0_
|[Dom.StopPropagation](Dom.StopPropagation)|Prevents further propagation of the current event in the capturing and bubbling phases.|_0.11.0_
|[Dom.Prompt](Dom.Prompt)|Instructs the browser to display a dialog with an optional message prompting the user to input some text, and to wait until the user either submits the text or cancels the dialog.|
|[Dom.Window](Dom.Window)|Returns the browser window object.|_0.11.0_


### Storage
Provides access to the browser local and session storage.
```qbasic
Import Storage From "lib/web/storage.bas"
```  
|Keyword|Description|
|-------|-----------|
|[Storage.Clear](Storage.Clear)|Clears all values from the browser storage.|
|[Storage.Get](Storage.Get)|Returns a value from browser storage identified by the storage key.|
|[Storage.Key](Storage.Key)|Returns the key from browser storage identified by the key's index.|
|[Storage.Length](Storage.Length)|Returns the number of values stored in browser storage.|
|[Storage.Remove](Storage.Remove)|Removes a value from browser storage identified by the storage key.|
|[Storage.Set](Storage.Set)|Sets value in browser storage identified by the storage key.|


## QB64PE Keywords
The QBJS project began during the period in which there was a single QB64 fork maintained by the [QB64 Team](https://github.com/QB64Team/qb64).
Since that time the QB64 Team was dissolved and new, separate forks were created to carry on QB64 maintenance/development.
The goals of QBJS are to maintain compatibility with this core, QB64 functionality which is common between each
of the descendants of the original QB64 project. Of the current forks, the [QB64 Phoenix Edition](https://www.qb64phoenix.com/) has emerged as
the only known fork with ongoing, active development.  While full compatibility with descendent forks are not
a stated goal of the QBJS project, for convenience, additions to the QB64 Core are being tracked here.
|Keyword|Support|Notes|
|-------|-------|-------|
|[$IncludeOnce](https://qb64phoenix.com/qb64wiki/index.php/$INCLUDEONCE)|Full|_Available in 0.11.0_|
|[_AndAlso](https://qb64phoenix.com/qb64wiki/index.php/ANDALSO)|Full|The underscore ( _ ) prefix is optional in QBJS.<br/>_Available in 0.11.0_|
|[_Negate](https://qb64phoenix.com/qb64wiki/index.php/NEGATE)|Full|The underscore ( _ ) prefix is optional in QBJS.<br/>_Available in 0.11.0_|
|[_OrElse](https://qb64phoenix.com/qb64wiki/index.php/ORELSE)|Full|The underscore ( _ ) prefix is optional in QBJS.<br/>_Available in 0.11.0_|

The majority of the QB64PE-specific keywords are provided through an optional include file which can be enabled by adding the following line at the top of the program:
```qbasic
'$Include: 'lib/compatibility/qb64pe.bi'
```
In addition to the keywords listed below, a large list of [QB64PE-specific constants](https://qb64phoenix.com/qb64wiki/index.php/Constants) will also be available when the compatibility file is included.  
|Keyword|Support|Notes|
|-------|-------|-------|
|[_Base64Encode$](https://qb64phoenix.com/qb64wiki/index.php/BASE64ENCODE$)|Full|_Available in 0.11.0_|
|[_Base64Decode$](https://qb64phoenix.com/qb64wiki/index.php/BASE64DECODE$)|Full|_Available in 0.11.0_|
|[_Clamp](https://qb64phoenix.com/qb64wiki/index.php/CLAMP)|Full|_Available in 0.11.0_|
|[_ColorChooserDialog](https://qb64phoenix.com/qb64wiki/index.php/COLORCHOOSERDIALOG)|Full|_Available in 0.11.0_|
|[_DecodeURL$](https://qb64phoenix.com/qb64wiki/index.php/DECODEURL$)|Full|_Available in 0.11.0_|
|[_EncodeURL$](https://qb64phoenix.com/qb64wiki/index.php/ENCODEURL$)|Full|_Available in 0.11.0_|
|[_FullPath$](https://qb64phoenix.com/qb64wiki/index.php/FULLPATH$)|Partial|All returned paths replace any backslashes with forward slashes.<br/>_Available in 0.11.0_|
|[_IIF](https://qb64phoenix.com/qb64wiki/index.php/IIF)|Full|_Available in 0.11.0_|
|[_InputBox$](https://qb64phoenix.com/qb64wiki/index.php/INPUTBOX$)|Full|_Available in 0.11.0_|
|[_LogError](https://qb64phoenix.com/qb64wiki/index.php/LOGERROR)|Partial|When the program is run in the QBJS IDE, log output is written to the Console panel.<br/>For compiled programs, log output is written to the browser console.<br/>_Available in 0.11.0_|
|[_LogInfo](https://qb64phoenix.com/qb64wiki/index.php/LOGINFO)|Partial|When the program is run in the QBJS IDE, log output is written to the Console panel.<br/>For compiled programs, log output is written to the browser console.<br/>_Available in 0.11.0_|
|[_LogMinLevel](https://qb64phoenix.com/qb64wiki/index.php/LOGMINLEVEL)|Full|_Available in 0.11.0_|
|_LogMinLevel&nbsp;(statement)|N/A|This method does not exist in QB64PE but is added here as a convenience to set the log level.|
|[_LogTrace](https://qb64phoenix.com/qb64wiki/index.php/LOGTRACE)|Partial|When the program is run in the QBJS IDE, log output is written to the Console panel.<br/>For compiled programs, log output is written to the browser console.<br/>_Available in 0.11.0_|
|[_LogWarn](https://qb64phoenix.com/qb64wiki/index.php/LOGWARN)|Partial|When the program is run in the QBJS IDE, log output is written to the Console panel.<br/>For compiled programs, log output is written to the browser console.<br/>_Available in 0.11.0_|
|[_Max](https://qb64phoenix.com/qb64wiki/index.php/MAX)|Full|_Available in 0.11.0_|
|[_MessageBox&nbsp;(statement)](https://qb64phoenix.com/qb64wiki/index.php/MESSAGEBOX)|Full|_Available in 0.11.0_|
|[_MessageBox&nbsp;(function)](https://qb64phoenix.com/qb64wiki/index.php/MESSAGEBOX_(function))|Full|_Available in 0.11.0_|
|[_Min](https://qb64phoenix.com/qb64wiki/index.php/MIN)|Full|_Available in 0.11.0_|
|[_MouseHidden](https://qb64phoenix.com/qb64wiki/index.php/MOUSEHIDDEN)|Full|_Available in 0.11.0_|
|[_NotifyPopup](https://qb64phoenix.com/qb64wiki/index.php/NOTIFYPOPUP)|Full|_Available in 0.11.0_|
|[_ReadFile$](https://qb64phoenix.com/qb64wiki/index.php/READFILE$)|Full|_Available in 0.11.0_|
|[_SaveImage](https://qb64phoenix.com/qb64wiki/index.php/SAVEIMAGE)|Partial|Currently, only the PNG file format is supported as an output format.<br/>_Available in 0.11.0_|
|[_ToStr$](https://qb64phoenix.com/qb64wiki/index.php/TOSTR$)|Full|_Available in 0.11.0_|
|[_WriteFile](https://qb64phoenix.com/qb64wiki/index.php/WRITEFILE)|Full|_Available in 0.11.0_|

