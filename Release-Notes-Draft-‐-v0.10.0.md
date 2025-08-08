Try out the release online here: https://boxgaming.github.io/qbjs/

# Release Highlights

## Language/Compatibility Enhancements
- Implicit variable declaration
- Integer division operator

## IDE Updates
- Code tabs


# Release Notes

### Language/Compatiblility Updates
- Add support for implicit variable declaration (#57)
- Added support for implicit arrays and option explicitarray directive
- Integer divison(\) operator doesn't round results like QB64 has documented (#147)
- Undeclared variables retain values when a program is run multiple times (#151)
- Implement QB64 Clipboard functions (#76)
- Update InKey$ to fill key press buffer when key is held down (#65)
  - Allow inkey$ buffer to fill at keydown
  - Fixed InKey mapping for space and escape.
- Variables declared in the main module are effectively "Shared" whether they are defined as such or not. (#158)
- The variable naming convention does not follow how it does on QBasic. (#33)
- PRINT - Trailing space not being printed for numeric variables (#84)
- Error loading standard web fonts (#152)
- Fixed error loading standard web fonts (#152)
- Fixes for method-level SHARED variable declarations. 
- Removed compiler warning for $NoPrefix since keyword prefixes are optional
- Fix erroneous block end error messages when used in combination with "$If Javascript"
- Fixes main module variable scoping (#158). 
- Add support for method-level consts
- Add compiler error for unterminated string constants
- Fix to reset current modules list on subsequent compilations
- Allow "ENDIF"
- Allow $ENDIF as well as $END IF
- Implements Sub Mid$
- Allow "?" to be used as shorthand for PRINT
- Implements _Clipboard$ (sub and func)
- Fix _Clipboard$ function not pasting (#136)
- Implements _ClipboardImage (sub and func)
- Adds a space after a number is printed.
- Updated to allow FileExists method to detect presence of http resources. Updated LoadFont method to work with relative URLs.

### New Language Features
- Add support for Function/Sub pointers (#156)
- Added support for function reference prefix "@" and Function and Sub as types
- Add extended standard library for common String operations (#157)

### IDE Updates
- Add syntax highlighting to Javascript tab (#145)
  - Fix for line number / gutter sizing issues with Javascript code tab (#148)
- Line numbers and javascript code lines are overlapping (#148)
- Enable editing/preview of files in VFS (#132)
- Added "blackout" theme
- Set focus to editor when clicking an error or warning in console (#142)
- Updated methods dialog in IDE to distinguish array parameters in method descriptions
- Add module info to error/warning data to support showing errors in appropriate source file
- updates to disable code editor(s) while program is executing
- Stops previous program at load
- Stops program before creating new project
- Adds console settings persistence IDE
- Adds 'New' button to IDE


## GX Fixes and Updates
- Added missing GX methods: GXEntitySequence, GXEntitySequences
- GX collision detection fixes
- fix to GX mapload for legacy web map format
- gx savemap fix