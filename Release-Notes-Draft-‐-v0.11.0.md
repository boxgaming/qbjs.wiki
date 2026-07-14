Try out the release online here: https://boxgaming.github.io/qbjs/

# Release Highlights

## New Language Features
### Import
Major updates to Import functionality to allow nested imports and relative import paths (#193)

### Standard Library Additions
|Library                                                               |Description|Methods Added|
|----------------------------------------------------------------------|-----------|-------------|
|[FileSystem](#filesystem)<br/>```lib/io/fs.bas```|Extended functionality for input/output related to the virtual filesystem.|GetFilename, GetParentPath, ReadText, WriteText
|**[Array Utilities](#array-utilities) <sup>NEW</sup>**<br/>```lib/lang/array.bas```|Provides extended functionality for interacting with native JavaScript arrays.|Add, At, Clear, Concat, Create, Every, Fill, Filter, IndexOf, Insert, Item, IsJSArray, IsQBArray, Join, LastIndexOf, Length, Pop, Push, Reduce, ReduceRight, Remove, Reverse, Shift, Slice, Sort, Splice, Unshift, ToQBArray 
|**[Object Utilities](#object-utilities)** NEW<br/>```lib/lang/object.bas```|Provides extended functionality for interacting with JavaScript objects.|Assign, GetProperty, HasProperty, Keys, SetProperty, RemoveProperty
|[String Utilities](#string-utilities)<br/>```lib/lang/string.bas```   |Provides extended common string utility methods.|FormatUsing
|**[System Library](#system-library)** NEW<br/>```lib/lang/system.bas```   |Provides low-level system access.|Await, Call, Construct, IsRunning, SetTimeout, TypeOf, TimeInMillis, ToFloat, ToInteger, ToBoolean, ToString
|**[Unit Testing](#unit-testing)** NEW<br/>```lib/test/unit-test.bas```|Provides methods for creating unit tests.|AssertEquals, AssertTrue, AssertFalse
|[Dom](#dom)                          <br/>```lib/web/dom.bas```       |Provides access to the current web page's document object model.|DialogClose, DialogShow, DialogShowModal, Document, GetAttribute, GetAttributeNames, GetElementsByClassName, HasFocus, Focus, RequestAnimationFrame, RequestFullscreen, SelectAll, SetAttribute, StopPropagation, Window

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

## Language/Compatibility Enhancements
This release contains a number of important language support updates which should greatly enhance the compatibility of QBJS with QBasic and QB64.

* Programs can now utilize the [$Include](https://github.com/QB64Official/qb64/wiki/$INCLUDE) metacommand to include source code from additional source files. 
* INPUT keyword will now utilize the virtual keyboard on mobile devices.
* Outstanding Select Case features have now been implemented:
  * SELECT CASE [lowerValue] TO [upperValue] 
  * SELECT EVERYCASE
  * EXIT SELECT
  * EXIT CASE
* Support for PRINT USING
* Additional miscellaneous keywords including:
  * COMMON, MKS$, MKD$, CVS, CVD

### QB64PE Compatibility
For the first time, this release includes support for QB64PE-specific functionality. For some context, the QBJS project began during the period in which there was a single QB64 fork maintained by the [QB64 Team](https://github.com/QB64Team/qb64). Since that time the QB64 Team was dissolved and new, separate forks were created to carry on QB64 maintenance and development. The goals of QBJS are to maintain compatibility with this core, QB64 functionality which is common between each of the descendants of the original QB64 project. Of the current forks, the [QB64 Phoenix Edition](https://www.qb64phoenix.com/) has emerged as the only known fork with ongoing, active development. While full compatibility with descendent forks is not a stated goal of the QBJS project, for certain compelling use cases, keywords compatible with Phoenix Edition may be added.

In this release, support has been added for the boolean operators _AndAlso, _OrElse, and _Negate. As part of the overarching effort to implement $Include, support for the $IncludeOnce metacommand has also been added. The parser has also been updated to  in  convenience, additions to the QB64 Core are being tracked here. In many cases corresponding functionality has already been implemented in QBJS via the QBJS standard libraries. However,  (For example, the boolean operators _AndAlso and _OrElse, borrowed from Visual Basic, will be included in QBJS version 0.11.0.)

Numerous other compatibility enhancements and fixes can be found in the full release notes below.



# Release Notes

### Language/Compatibility Updates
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
- Major updates to Import functionality to allow nested imports and relative import paths (#193)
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

