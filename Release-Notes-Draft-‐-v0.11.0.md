Try out the release online here: https://boxgaming.github.io/qbjs/

# Release Highlights

## Language/Compatibility Enhancements
This release contains a number of important language support updates which should greatly enhance the compatibility of QBJS with QBasic and QB64.

### Implicit Variable Declaration

### Integer Division Operator

### More Keywords
Support has been added for QBasic Mid$ statement as well as the QB64 Clipboard methods:
- _Clipboard (statement)
- _Clipboard (function)
- _ClipboardImage (statement)
- _ClipboardImage (function)

Numerous other compatibility enhancements and fixes can be found in the full release notes below.

## New Language Features
This release adds support for [Method Pointers](https://github.com/boxgaming/qbjs/wiki/QBasic-Language-Support-v0.10.0#method-pointers) which provide the ability to define Functions and Subs as variable types. Pointers to existing subs or functions can be referenced with the new '@' operator.  Also included is a new standard [String library](https://github.com/boxgaming/qbjs/wiki/Supported-Keywords#string-utilities) containing commonly used string operations (e.g. Replace, Split) as well as advanced regular expression matching.

## IDE Updates

# Release Notes

### Language/Compatibility Updates
- Major updates to Import functionality to allow nested imports and relative import paths (#193)
- Added support for $Include directive (#64)
- SELECT CASE enhancements
  - Added support for Select CASE [lowerValue] TO [upperValue] (#169) and EVERYCASE (#191)
  - Added support for "Exit Select" (#143)
  - Added support for "Exit Case" (#143)
- Added support for PRINT USING (#107). 
- Added support for COMMON (#198)
- Added support for remaining MKn$, CVn functions (#72)
- Fix for #179 - Arithmetic expressions in a dim statement with arrays are not evaluated correctly
- Round floating-point values when assigned to integer type variables (#186)
- Updated all methods returning color values to return numeric version rather than hidden object representation (#190)
- Enable virtual keyboard for INPUT on mobile (#66)
- QB64PE
  - Added support for boolean operators: AndAlso, OrElse and Negate (#187)
  - Updated parser to allow main module code to appear between and after sub and function definitions (#194)
  - Added support for $IncludeOnce directive (#196)
  - Added include file to enable QB64PE-specific keywords:  
     _BASE64ENCODE$, _BASE64DECODE$, _CLAMP, _ColorChooserDialog, _DECODEURL$, _ENCODEURL$, _FULLPATH$, _IIF, _INPUTBOX$, _LOGERROR, _LOGINFO, _LOGMINLEVEL, _LOGTRACE, _LOGWARN, _MAX, _MESSAGEBOX (statement), _MESSAGEBOX (function), _MIN, _MOUSEHIDDEN, _NOTIFYPOPUP, _READFILE$, _SAVEIMAGE, _TOSTR$, _UFONTHEIGHT, _UPRINTWIDTH, _WRITEFILE  

### New Language Features
- Additions to existing standard libraries
  - Dom Library
    - Add event and process control methods to Dom extension library (#185)
    - Added accessor methods for window and document objects
    - Added Attribute access methods. Added GetElementsByClassName. Updated to utilize Sys and JSArrray libraries.
  - String Library
    - Updated to utilize Sys and JSArrray libraries.
    - Added explicit string conversion to all applicable methods
    - Added FormatUsing, a new utility function to the which uses the same formatting logic as "PRINT USING".
  - FS Library
    - Added new utility methods ReadText, WriteText, GetFilename, GetParentPath
- New standard libraries
  - Array Library
    - Added standard library for interacting with native javascript arrays (#183)
  - System Library
    - Added system library to allow invocation of any javascript method as well as low-level utility methods
    - Added ability to create a new native javascript object. Moved setTimeOut from web\dom to lang\system library
  - Object Library
    - Added new low-level library for working with objects. Updated compiler to be able to use imported libraries.
- Added new unit test framework

### IDE Updates
- Fixed issue preventing focus from being correctly set back to the editor when selecting a method from the methods (f2) dialog.*** - is it though??
- IDE - Updated to escape html written to console as part of an error message
- Add link in About dialog to wiki page with open source attributions and licenses. (#135)

### General Fixes
- Added missing FreeFile keyword implementation
- Fixed typo in Tan method
- Updated Hex$ and Oct$ methods to round any decimal input values
- Fix to Val method to support lowercase numeric base prefixes: "&h", "&o", "&b"
- Added logic to reduce chance of mis-identifying equals condition as variable assignment
- Fixed bug with RmDir method
- Fixed JS reserved words as method parameter issue (#199)
- Fixed CSng and CDbl functions (#200)

