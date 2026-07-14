This page tracks the list of keywords that are not (yet) supported by QBJS.  One of the major goals of the project
is to be as compatible as is feasible with QBasic 4.5 and QB64 Core.  For purposes of this compatibility discussion,
QB64 Core is defined as the last common version of QB64 (2.0.2) before the dissolution of the [QB64 Team project](https://github.com/QB64Team/qb64)
and separate forks were created. For convenience, a compatibility list is also being maintained here with the
[Phoenix fork](https://www.qb64phoenix.com/) as at the time of this writing it is the only QB64 project with active, ongoing development.

* [QBasic 4.5](#qbasic-45)
* [QB64 Core](#qb64-core)
* [_QB64 Phoenix Edition_](#qb64-phoenix-edition)

## QBasic 4.5

Keyword|Summary|Issue&nbsp;#
-------|-------|-------
ACCESS (file statement)|sets the read and write access of a file when opened.|
ALIAS (QB64 DECLARE LIBRARY statement)|denotes the actual name of an imported FUNCTION or SUB procedure.|
_ANY_|_Not implemented in QB64._|
ASC (statement)|Change a character at any position of a predefined STRING|
BLOAD (statement)|transfers the contents of a BINARY BSAVE file to a specific Arrays.|
BSAVE (statement)|transfers the contents of an Arrays to a specified size BINARY file.|
BYVAL (statement)|assigns a numerical variable value by its value, not the name.|
CALL ABSOLUTE (statement)|is used to access computer interrupt registers.|
_CALLS (non-BASIC call statement)_|_Not implemented in QB64._|
_CDECL (DECLARE (non-BASIC statement))_|_Not implemented in QB64._|
CHAIN (statement)|sends a program to another specified program module or compiled program.|
CLEAR (statement)|sets all variable and array values to zero number values or empty STRINGs.|
COMMON (statement)|sets a variable name as shared by CHAINed program modules.|
CVD (function)|returns the DOUBLE numerical value of an 8 byte MKD$ STRING.|[#72](https://github.com/boxgaming/qbjs/issues/72)
CVDMBF (function)|returns the DOUBLE numerical value of a MKDMBF$ STRING.|[#73](https://github.com/boxgaming/qbjs/issues/73)
CVS (function)|returns the SINGLE numerical value of a 4 byte MKS$ STRING.|[#72](https://github.com/boxgaming/qbjs/issues/72)
CVSMBF (function)|returns the SINGLE numerical value of a MKSMBF$ STRING.|[#73](https://github.com/boxgaming/qbjs/issues/73)
_DATE$ (statement)_|_sets the date of the Operating System using a mm-dd-yyyy STRING format. (Not implemented in QB64)_|
DECLARE (BASIC statement)|declares a SUB or FUNCTION procedure at the start of a program. Not required in QB64.|
_DECLARE (non-BASIC statement)_|_declares non-basic SUB or FUNCTION procedures. Not implemented in QB64._|
DECLARE LIBRARY|declares a C++, SDL or Operating System SUB or FUNCTION to be used.|
DECLARE DYNAMIC LIBRARY|declares DYNAMIC, CUSTOMTYPE or STATIC library(DLL) SUB or FUNCTION.|
_DEF FN_|_Not implemented in QB64._|
DEF SEG (statement)|defines a segment in memory to be accessed by a memory procedure.|
DEFDBL (statement)|defines a set of undefined variable name starting letters as DOUBLE type numerical values.|
DEFINT (statement)|defines a set of undefined variable name starting letters as INTEGER type numerical values.|
DEFLNG (statement)|defines a set of undefined variable name starting letters as LONG type numerical values.|
DEFSNG (statement)|defines a set of undefined variable name starting letters as SINGLE type numerical values.|
DEFSTR (statement)|defines a set of undefined variable name starting letters as STRING type values.|
$DYNAMIC (Metacommand)|used at the start of a program to set all program arrays as changeable in size using REDIM.|
_END DEF_|_Not implemented in QB64._|
EQV (logic operator)|is used to compare two numerical values bitwise.|
_ERDEV (function)_|_returns an error code from the last device to create an error. (Not implemented in QB64)_|
_ERDEV$ (function)_|_returns the 8 character name of the last device to declare an error as a STRING. (Not implemented in QB64)_|
ERASE (statement)|clears the values from $STATIC arrays and completely removes $DYNAMIC arrays.|
ERL (error function)|returns the closest line number before an error occurred if line numbers are used.|
ERR (function)|returns the ERROR Codes when a program error occurs.|
_EXIT DEF_|_Not implemented in QB64._|
FIELD (statement)|defines the variable sizes to be written or read from a file.|[#59](https://github.com/boxgaming/qbjs/issues/59)
_FRE (function)_|_returns the number of bytes of Memory available to running programs. (Not implemented in QB64)_|
FREE (QB64 TIMER statement)|frees a numbered TIMER event in QB64.|
GET (TCP/IP statement)|reads a connection port to return a value.|
GET (graphics statement)|maps an area the current SCREEN video information and places it in an INTEGER arrays.|
GOSUB (statement)|sends the program to a designated line label procedure in the main program.|
GOTO (statement)|sends the program to a designated line number or line label in a procedure.|
INP (function)|returns a numerical value from a specified port register address. See Keyboard scancodes|
IMP (logic operator)|is used to compare two numerical values bitwise.|
$INCLUDE (Metacommand)|designates a text code library file to include with the program.|[#64](https://github.com/boxgaming/qbjs/issues/64)
INPUT$ (function)|returns a designated number of STRING bytes from the keyboard entry or a file number.|
INTERRUPT (statement)|is used to access computer interrupt registers.|
INTERRUPTX (statement)|is used to access computer interrupt registers.|
_IOCTL (statement)_|_Not implemented in QB64._|
_IOCTL$ (function)_|_Not implemented in QB64._|
KEY n (statement)|used with ON KEY(n) events to assign a "softkey" string to a key or create a user defined key.|
KEY(n) (statement)|used with ON KEY(n) events to assign, enable, disable or suspend event trapping.|
KEY LIST (statement)|lists the 12 Function key soft key string assignments going down left side of screen.|
KEY LIST|displays the current ON KEY(n) function key (F1 to F10) "soft key" settings.|
LOCK (statement)|restricts access to portions or all of a file by other programs or processes.|
LPOS (function)|returns the printer head position.|
LPRINT (statement)|sends STRING data to the default LPT or USB printer.|
LPRINT USING (statement)|sends template formatted text to the default LPT or USB printer.|
LSET (statement)|left justifies the text in a string so that there are no leading spaces.|
MKD$ (function)|returns an 8 byte ASCII STRING representation of a DOUBLE numerical value.|[#72](https://github.com/boxgaming/qbjs/issues/72)
MKDMBF$ (function)|returns an 8 byte Microsoft Binary Format STRING representation of a DOUBLE numerical value.|[#73](https://github.com/boxgaming/qbjs/issues/73)
MKS$ (function)|returns a 4 byte ASCII STRING representation of a SINGLE numerical value.|[#72](https://github.com/boxgaming/qbjs/issues/72)
MKSMBF$ (function)|returns an 8 byte Microsoft Binary Format STRING representation of a DOUBLE numerical value.|[#73](https://github.com/boxgaming/qbjs/issues/73)
OFF (event statement)|turns off all ON event checking.|
ON COM(n) (statement)|sets up a COM port event procedure call.|
ON ERROR (statement)|sets up and activates an error event checking procedure call. Use to avoid program errors.|
ON KEY(n) (statement)|sets up a keyboard key entry event procedure.|
_ON PEN (statement)_|_sets up a pen event procedure call. (Not implemented in QB64)_|
_ON PLAY(n) (statement)_|_sets up a PLAY event procedure call. (Not implemented in QB64)_|
ON STRIG(n) (statement)|sets up a joystick button event procedure call.|
ON TIMER(n) (statement)|sets up a timed event procedure call.|
_ON UEVENT (statement)_|_Not implemented in QB64._|
ON...GOSUB (statement)|sets up a numerical event procedure call.|
ON...GOTO (statement)|sets up a numerical event procedure call.|
OPEN COM (statement)|opens a serial communication port for access at a certain speed and mode.|
OPTION BASE (statement)|can set the lower boundary of all arrays to 1.|
OUT (statement)|writes numerical data to a specified register port.|
PALETTE (statement)|sets the Red, Green and Blue color attribute intensities using a RGB multiplier calculation.|
PALETTE USING (statement)|sets the color intensity settings using a designated arrays.|
PEEK (function)|returns a numerical value from a specified segment address in memory.|
_PEN (function)_|_returns requested information about the lightpen device used. (Not implemented in QB64)_|
_PEN (statement)_|_enables/disables or suspends event trapping of a lightpen device. (Not implemented in QB64)_|
PCOPY (statement)|swaps two designated memory page images when page swapping is enabled in the SCREEN statement.|
_PLAY(n) (function)_|_returns the number of notes currently in the background music queue. (Not implemented in QB64)_|
PMAP (function)|returns the physical or WINDOW view graphic coordinates.|
POKE (statement)|writes a numerical value to a specified segment address in memory.|
PRINT USING (statement)|prints a template formatted STRING to the SCREEN.|[#107](https://github.com/boxgaming/qbjs/issues/107)
PRINT USING (file statement)|prints a template formatted STRING to a file.|[#107](https://github.com/boxgaming/qbjs/issues/107)
PUT (TCP/IP statement)|sends raw data to a user's connection handle.|
PUT (graphics statement)|places pixel data stored in an INTEGER array to a specified area of the SCREEN.|
RANDOM (file mode)|creates a file or opens an existing file to GET and PUT records of a set byte size.|[#59](https://github.com/boxgaming/qbjs/issues/59)
RESET (statement)|closes all files and writes the directory information to a diskette before it is removed from a disk drive.|
RESUME (statement)|an ERROR Codes handling procedure exit that can send the program to a line number or the NEXT code line.|
RETURN (statement)|returns the program to the code immediately following a GOSUB call.|
RSET (statement)|right justifies a string value so that any end spaces are moved to the beginning.|
RUN (statement)|clears and restarts the program currently in memory or executes another specified program.|
SADD (function)|returns the address of a STRING variable as an offset from the current data segment.|
_SETMEM (function)_|_sets the memory to use. (Not implemented in QB64)_|
SHELL (statement)|sends STRING commands to the command line. SHELL calls will not affect the current path.|
SHELL (function)|executes an external command or calls another program. Returns codes sent by END or SYSTEM.|
_SIGNAL (OS 2 event)_|_Not implemented in QB64._|
SPC (function)|moves the text cursor a number of spaces on the SCREEN.|
STICK (function)|returns the present joystick position.|
STOP (statement)|stops a program when troubleshooting or stops an ON event.|
STRIG (function)|returns the joystick button press values when read.|
STRIG(n) (statement)|controls event trapping for a particular joystick or game pad device button.
TAB (function)|moves a designated number of columns on the SCREEN.|
_TIME$ (statement)_|_Not implemented in QB64._|
_TRON_|_Not implemented in QB64._|
_TROFF_|Not implemented in QB64.|
UNLOCK (statement)|unlocks a designated file or portions of it.|
_UEVENT (statement)_|_Not implemented in QB64._|
VARPTR (function)|returns the segment pointer address in memory.|
VARSEG (function)|returns the segment address of a value in memory.|
VIEW (graphics statement)|sets up a graphic view port area of the SCREEN.|[#63](https://github.com/boxgaming/qbjs/issues/63)
VIEW PRINT (statement)|sets up a text viewport area of the SCREEN.|
WAIT (statement)|waits until a vertical retrace is started or a SCREEN draw ends.|
WIDTH (statement)|sets the text column and row sizes in several SCREEN modes.|
_WIDTH LPRINT_|_Not implemented in QB64._|


## QB64 Core
Keyword|Summary|Issue&nbsp;#
-------|-------|-------
$ASSERTS (metacommand)|Enables the _ASSERT macro|
$CHECKING (QB64 C++ Metacommand)|turns event error checking OFF or ON.|
$COLOR (metacommand)|includes named color constants in a program|
$CONSOLE (QB64 Metacommand)|creates a console window that can be used throughout a program.|
$DEBUG (metacommand)|enables debugging features, allowing you to step through your code line by line|
$ERROR (precompiler metacommand)|used to trigger compiler errors.|
$EXEICON (Pre-Compiler Metacommand)|used with a .ICO icon file name to embed the image into the QB64 executable.|
$LET (Pre-Compiler Metacommand)|used to set a flag variable for the precompiler.|
$NOPREFIX (metacommand)|allows QB64-specific keywords to be used without the underscore prefix.|
$RESIZE (Metacommand)|used with ON allows a user to resize the program window where OFF does not.|
$SCREENHIDE ([QB64 [Metacommand]])|hides the program window from view.|
$SCREENSHOW (QB64 Metacommand)|displays that program window after it was hidden by $SCREENHIDE.|
$STATIC (Metacommand)|used at the start of a program to set all program arrays as unchangeable in size using DIM.|
$VERSIONINFO (Metacommand)|adds metadata to Windows only binaries for identification purposes across the OS.|
$VIRTUALKEYBOARD (Metacommand - Deprecated)|turns the virtual keyboard ON or OFF for use in touch-enabled devices|
_ACCEPTFILEDROP (statement)|turns a program window into a valid drop destination for dragging files from Windows Explorer.|[#75](https://github.com/boxgaming/qbjs/issues/75)
_ALLOWFULLSCREEN (statement)|allows setting the behavior of the ALT+ENTER combo.|
_ASSERT (statement)|Performs debug tests.|
_AXIS (function)|returns a SINGLE value between -1 and 1 indicating the maximum distance from the device axis center, 0.|
_BLEND (statement)|statement turns on 32 bit alpha blending for the current image or screen mode and is default.|
_BLEND (function)|returns -1 if enabled or 0 if disabled by _DONTBLEND statement.|
_BLINK (statement)|statement turns blinking colors on/off in SCREEN 0|
_BLINK (function)|returns -1 if enabled or 0 if disabled by _BLINK statement.|
_BUTTON (function)|returns -1 when a controller device button is pressed and 0 when button is released.|
_BUTTONCHANGE (function)|returns -1 when a device button has been pressed and 1 when released. Zero indicates no change.|
_CINP (function)|Returns a key code from $CONSOLE input|
_CLEARCOLOR (function)|returns the current transparent color of an image.|
_CLEARCOLOR (statement)|sets a specific color index of an image to be transparent|
_CLIP (PUT (graphics statement) graphics option)|allows placement of an image partially off of the screen.|
_CONNECTED (function)|returns the status of a TCP/IP connection handle.|
_CONNECTIONADDRESS$ (TCP/IP function)|returns a connected user's STRING IP address value using the handle.|
_CONSOLE (statement)|used to turn a console window OFF or ON or to designate _DEST _CONSOLE for output.|
_CONSOLEINPUT (function)|fetches input data from a $CONSOLE window to be read later (both mouse and keyboard)|
_CONSOLETITLE (statement)|creates the title of the console window using a literal or variable STRING.|
_CONTROLCHR (statement)|OFF allows the control characters to be used as text characters. ON (default) can use them as commands.|
_CONTROLCHR (function)|returns the current state of _CONTROLCHR as 1 when OFF and 0 when ON.|
_COPYPALETTE (statement)|copies the color palette intensities from one 4 or 8 BPP image to another image.|
_CV (function)|converts any _MK$ STRING value to the designated numerical type value.|
_DEFINE (statement)|defines a range of variable names according to their first character as a data type.|
_DEPTHBUFFER (statement)|enables, disables, locks or clears depth buffering.|
_DEVICE$ (function)|returns a STRING expression listing a designated numbered input device name and types of input.|
_DEVICEINPUT (function)|returns the _DEVICES number of an _AXIS, _BUTTON or _WHEEL event.|
_DEVICES (function)|returns the number of input devices found on a computer system including the keyboard and mouse.|
_DISPLAYORDER (statement)|designates the order to render software, hardware and custom-opengl-code.|
_DONTBLEND (statement)|statement turns off default _BLEND 32 bit _ALPHA blending for the current image or screen.|
_DONTWAIT (SHELL action)|specifies that the program should not wait until the shelled command/program is finished.|
_DROPPEDFILE (function)|returns the list of items (files or folders) dropped in a program's window after _ACCEPTFILEDROP is enabled.|[#75](https://github.com/boxgaming/qbjs/issues/75)
_ERRORLINE (function)|returns the source code line number that caused the most recent runtime error.|
_ERRORMESSAGE$ (function)|returns a human-readable message describing the most recent runtime error.|
_EXIT (function)|prevents a user exit and indicates if a user has clicked the close X window button or CTRL + BREAK.|
_FINISHDROP (statement)|resets _TOTALDROPPEDFILES and clears the _DROPPEDFILE list of items (files/folders).|[#75](https://github.com/boxgaming/qbjs/issues/75)
_FREETIMER (function)|returns an unused timer number value to use with ON TIMER(n).|
_GLRENDER (statement)|sets whether context is displayed, on top of or behind the software rendering.|
_HIDE (SHELL action)|hides the command line display during a shell.|
_ICON (statement)|designates a _LOADIMAGE image file handle to be used as the program's icon or loads the embedded icon (see $EXEICON).|
_INCLERRORFILE$ {function)|returns the name of the original source code $INCLUDE module that caused the most recent error.|
_INCLERRORLINE (function)|returns the line number in an included file that caused the most recent error.|
_LASTAXIS (function)|returns the number of axis available on a specified number device listed by _DEVICE$.|
_LASTBUTTON (function)|returns the number of buttons available on a specified number device listed by DEVICE$.|
_LASTWHEEL (function)|returns the number of scroll wheels available on a specified number device listed by _DEVICE$.|
_MAPTRIANGLE (statement)|maps a triangular image source area to put on a destination area.|[#58](https://github.com/boxgaming/qbjs/issues/58)
_MAPUNICODE (statement)|maps a Unicode value to an ASCII code number.|
_MAPUNICODE (function)|returns the Unicode (UTF32) code point value of a mapped ASCII character code.|
_MEM (function)|returns _MEM block referring to the largest continuous memory region beginning at a designated variable's offset.|
_MEM (variable type)|contains read only dot elements for the OFFSET, SIZE, TYPE and ELEMENTSIZE of a block of memory.|
_MEMCOPY (statement)|copies a value from a designated OFFSET and SIZE TO a block of memory at a designated OFFSET.|
_MEMELEMENT (function)|returns a _MEM block referring to a variable's memory (but not past it).|
_MEMEXISTS (function)|verifies that a memory block exists for a memory variable name or returns zero.|
_MEMFILL (statement)|fills a designated memory block OFFSET with a certain SIZE and TYPE of value.|
_MEMFREE (statement)|frees a designated memory block in a program. Only free memory blocks once.|
_MEMGET (statement)|reads a value from a designated memory block at a designated OFFSET|
_MEMGET (function)|returns a value from a designated memory block and OFFSET using a designated variable TYPE.|
_MEMIMAGE (function)|returns a _MEM block referring to a designated image handle's memory|
_MEMNEW (function)|allocates new memory with a designated SIZE and returns a _MEM block referring to it.|
_MEMPUT (statement)|places a designated value into a designated memory block OFFSET|
_MEMSOUND (function)|Returns a _MEM value referring to a sound's raw data in memory using a designated sound handle created by the _SNDOPEN or _SNDNEW function
_MK$ (function)|converts a numerical value to a designated ASCII STRING value.|
_MOUSEMOVE (statement)|moves the mouse pointer to a designated position on the program SCREEN.|
_MOUSEMOVEMENTX (function)|returns the relative horizontal position of the mouse cursor compared to the previous position.|
_MOUSEMOVEMENTY (function)|returns the relative vertical position of the mouse cursor compared to the previous position.|
_MOUSEPIPECLOSE (function)|_undocumented QB64 keyword_|
_MOUSEPIPEOPEN (function)|creates a pipe handle value for a mouse when using a virtual keyboard.|
_NUMLOCK (function)|returns -1 when Num Lock is on|[#77](https://github.com/boxgaming/qbjs/issues/77)
_OFFSET (function)|returns the memory offset of a variable when used with DECLARE LIBRARY or _MEM only.|
_OPENCLIENT (TCP/IP function)|connects to a Host on the Internet as a Client and returns the Client status handle.|
_OPENCONNECTION (TCP/IP function)|open's a connection from a client that the host has detected and returns a status handle.|
_OPENHOST (TCP/IP function)|opens a Host and returns a Host status handle.|
_PALETTECOLOR (function)|return the 32 bit attribute color setting of an image or screen page handle's palette.|
_PIXELSIZE (function)|returns the pixel palette mode of a designated image handle.|
_PRINTIMAGE (statement)|sends an image to the printer that is stretched to the current printer paper size.|
_RESIZE (statement)|sets resizing of the window ON or OFF and sets the method as _STRETCH or _SMOOTH.|
_SCALEDHEIGHT (function)|_undocumented QB64 keyword_|
_SCALEDWIDTH (function)|_undocumented QB64 keyword_|
_SCROLLLOCK (function)|returns -1 when Scroll Lock is on|[#77](https://github.com/boxgaming/qbjs/issues/77)
_SCREENCLICK (statement)|simulates clicking on a point on the desktop screen with the left mouse button.|
_SCREENHIDE (statement)|hides the program window from view.|
_SCREENICON (function)|returns -1 or 0 to indicate if the window has been minimized to an icon on the taskbar.|
_SCREENICON (statement)|minimizes the program window to an icon on the taskbar.|
_SCREENIMAGE (function)|creates an image of the current desktop and returns an image handle.|
_SCREENPRINT (statement)|simulates typing text into a Windows program using the keyboard.|
_SCREENSHOW (statement)|displays the program window after it has been hidden by _SCREENHIDE.|
_SETALPHA (statement)|sets the alpha channel transparency level of some or all of the pixels of an image.|
_SHELLHIDE (function)|returns the code sent by a program exit using END or SYSTEM followed by an INTEGER value.|
_SNDBAL (statement)|attempts to set the balance or 3D position of a sound file.|
_SNDCOPY (function)|copies a sound handle value to a new designated handle.|
_SNDGETPOS (function)|returns the current playing position in seconds from a sound file.|
_SNDLEN (function)|returns the length of a sound in seconds from a sound file.|
_SNDLIMIT (statement)|stops playing a sound after it has been playing for a set number of seconds.|
_SNDOPENRAW (function)|opens a new channel to shove _SNDRAW content into without mixing.|
_SNDPAUSED (function)|returns the current pause status of a sound file handle.|
_SNDPLAYCOPY (statement)|copies a sound handle, plays it and automatically closes the copy when done.|
_SNDPLAYFILE (statement)|directly plays a designated sound file.|
_SNDPLAYING (function)|returns the current playing status of a sound handle.|
_SNDRATE (function)|returns the sound card sample rate to set _SNDRAW durations.|
_SNDRAW (statement)|creates mono or stereo sounds from calculated wave frequency values.|
_SNDRAWDONE (statement)|pads a _SNDRAW stream so the final (partially filled) buffer section is played.|
_SNDRAWLEN (function)|returns a value until the _SNDRAW buffer is empty.|
_SNDSETPOS (statement)|sets the playing position of a sound handle.|
_TOTALDROPPEDFILES (function)|returns the number of items (files or folders) dropped in a program's window after _ACCEPTFILEDROP is enabled.|[#75](https://github.com/boxgaming/qbjs/issues/75)
_WHEEL (function)|returns -1 when a control device wheel is scrolled up and 1 when scrolled down. Zero indicates no activity.|
_WINDOWHANDLE (function)|returns the window handle assigned to the current program by the OS. Windows-only.|
_WINDOWHASFOCUS (function)|returns true (-1) if the current program's window has focus. Windows-only.|

## QB64 Phoenix Edition
The QBJS project began during the period in which there was a single QB64 fork maintained by the [QB64 Team](https://github.com/QB64Team/qb64).
Since that time the QB64 Team was dissolved and new, separate forks were created to carry on QB64 maintenance/development.
The goals of QBJS are to maintain compatibility with this core, QB64 functionality which is common between each
of the descendants of the original QB64 project. Of the current forks, the [QB64 Phoenix Edition](https://www.qb64phoenix.com/) has emerged as
the only known fork with ongoing, active development.  While full compatibility with descendent forks are not
a stated goal of the QBJS project, for convenience, additions to the QB64 Core are being tracked here.  In many cases
corresponding functionality has already been implemented in QBJS via the [QBJS standard libraries](https://github.com/boxgaming/qbjs/wiki/Supported-Keywords#qbjs-standard-modules).  However,
for certain compelling use cases, keywords compatible with Phoenix Edition may be added.  (For example, the boolean
operators _AndAlso and _OrElse, borrowed from Visual Basic, will be included in QBJS version 0.11.0.)
Keyword|Summary|Issue&nbsp;#
-------|-------|-------
$EMBED|used to embed any designated file (e.g. images, sounds, fonts and all other file types) into the compiled EXE file.
$INCLUDEONCE|when placed in include files, prevents that file's contents from being injected multiple times into a program, even if the file is included multiple times directly or indirectly through other include files.|[#196](https://github.com/boxgaming/qbjs/issues/196)
$UNSTABLE|exists as a way to allow usage of new language features before they are finalized as part of the language.
$FORMAT|controls the code formatting behavior of the IDE and the -y command line switch (formatting mode).
$USELIBRARY|used to include a library from the QB64-PE Libraries Pack add-on.
_ADLER32|returns the Adler-32 checksum of any arbitrary string.
_ANDALSO|a boolean logical operator that performs short-circuiting logical conjunction on two expressions.|[#187](https://github.com/boxgaming/qbjs/issues/187)
_BASE64ENCODE$|encodes a string containing binary or textual data into Base64 format.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include
_BASE64DECODE$|decodes a Base64-encoded string back to its original binary or textual representation.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_BRIGHTNESS32|returns the brightness value (HSB colorspace) of a given 32-bit ARGB color.
_CAST|performs a C-like cast of a numerical value to a specified numerical type.
_CLAMP|forces the given numeric value into a specific range, returning either the given value as is, or the closest boundary if the range is exceeded.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_COLORCHOOSERDIALOG|displays a standard color picker dialog box.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include
_COMPILEDATE$|returns the date when a program was compiled.
_COMPILETIME$|returns the time in the day when a program was compiled.
_COMPILERVERSION$|returns the QB64-PE compiler version used to compile a program.
_CRC32|returns the Crc-32 checksum of any arbitrary string.
_DECODEURL$|the counterpart for _ENCODEURL$, it returns the decoded plain text URL of the given encoded URL.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_EMBEDDED$|used to recall the data of a file which was earlier embedded into the EXE file using the $EMBED metacommand.
_ENCODEURL$|returns the so called percent encoded representation of the given URL.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_FILES$|returns a file or directory name that matches the specified pattern.
_FULLPATH$|returns an absolute or full path name for the specified relative path name.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_HSB32|specifies a color using the HSB colorspace and returns the 32-bit ARGB color value representing the color with the specified hue, saturation and brightness.
_HSBA32|specifies a color using the HSB colorspace and returns the 32-bit ARGB color value representing the color with the specified hue, saturation, brightness and opacity level (alpha channel).
_HUE32|returns the hue value (HSB colorspace) of a given 32-bit ARGB color.
_IIF|a conditional operator-like feature allowing conditional evaluations with short-circuiting behavior.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_INPUTBOX$|displays a prompt in a dialog box|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_LOGERROR|writes a log message at the Error level with an accompanying stacktrace.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_LOGINFO|writes a log message at the Information level.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_LOGMINLEVEL|returns the current minimum logging level that is being output.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_LOGTRACE|statement writes a log message at the Trace level.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_LOGWARN|writes a log message at the Warning level.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_MAX|returns the greater of two given numeric values.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include
_MD5$|returns the MD5 hash value of any arbitrary string.
_MESSAGEBOX (statement)|displays a message dialog box.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_MESSAGEBOX (function)|displays a message dialog box, which presents a message and returns the button ID clicked by the user.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_MIN|returns the lesser of two given numeric values.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_MOUSEHIDDEN|returns a boolean value according to the current mouse cursor state (hidden or visible).|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include
_MIDISOUNDBANK|enables _SNDOPEN to use an external FM Bank or SoundFont when playing MIDI files.
_NEGATE|a boolean logical operator that will change a false statement to a true one and vice-versa.|[#187](https://github.com/boxgaming/qbjs/issues/187)
_NOTIFYPOPUP|shows a system notification.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include
_OPENFILEDIALOG$|displays a standard dialog box that prompts the user to open a file.
_ORELSE|a boolean logical operator that performs short-circuiting inclusive logical disjunction on two expressions.|[#187](https://github.com/boxgaming/qbjs/issues/187)
_READFILE$|returns the complete contents of a file in a single string, but without the usual overhead.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_RETAIN|preserves the current contents of dynamic arrays, when resizing or changing indices.
_ROR|rotates the bits of a numerical value to the right.
_ROL|rotates the bits of a numerical value to the left.
_SATURATION32|returns the saturation value (HSB colorspace) of a given 32-bit ARGB color.
_SAVEFILEDIALOG$|displays a standard dialog box that prompts the user to save a file.
_SAVEIMAGE|saves the contents of an image or screen page to an image file.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_SELECTFOLDERDIALOG$|displays a dialog box that enables the user to select a folder (directory).
_SNDRAWBATCH|plays a batch of sound wave sample frequencies created by a program. 
_STATUSCODE|gives the HTTP status code of an HTTP response that was opened using _OPENCLIENT.
_TOSTR$|returns the STRING representation of a numerical value. It's a successor of the legacy STR$ function.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_UCHARPOS|calculates the starting pixel positions of every codepoint of the text string (0 being the starting pixel position of the first codepoint).
_UFONTHEIGHT|returns the global glyph height (incl. ascender/descender) of a font loaded by _LOADFONT.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_ULINESPACING|returns the vertical line spacing (distance between two consecutive baselines) in pixels.
_UPRINTWIDTH|returns the width in pixels of the text string specified.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include 
_UPRINTSTRING|prints ASCII / UNICODE text strings using graphic column and row coordinate positions.
_WAVE|defines the waveform shape for a specified audio channel when used with SOUND or PLAY.
_WRITEFILE|writes a string into a new file, overwriting an existing file of the same name.|[#195](https://github.com/boxgaming/qbjs/issues/195) - via $Include|

In addition to the keywords above the Phoenix Edition has also added the following large list of predefined constants:  
https://qb64phoenix.com/qb64wiki/index.php/Constants  
_Support will be added via $Include - [#195](https://github.com/boxgaming/qbjs/issues/195)_