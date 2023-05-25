Future updates for planned releases will be maintained here as the project progresses.  

_Note: Checked items indicate that the fix/enhancement has been pushed to the [QBJS-Dev](https://boxgm.itch.io/qbjs-dev) server._

### 0.7.0
#### Enhancements
- [x] Add Extended 2D graphics library
- [x] Add Console output library
- [x] Add File I/O extension library
  - Support for file listing, upload and download
- [x] IDE enhancements
  - [x] Support for multiple IDE themes
    - Default (QB64 dark dark blue)
    - QBasic (classic old school look-and-feel)
    - Windows Classic
    - VSCode Dark
  - [x] Run current program when F5 is pressed
  - [x] Show share/export dialog when F11 is pressed
  - [x] Allow resizing of IDE panels
- [x] Add support for querying the current foreground and background color
  - _DefaultColor, _BackgroundColor
- [x] Add support for setting font display behavior
  - _PrintMode
- [x] Add support for custom fonts
  - [x] _Font, _LoadFont, _FreeFont
- [x] Add support for mouse scroll wheel (_MouseWheel)

#### Fixes
- [x] String$ method not working correctly when character code passed for second parameter
- [x] Missing _FontHeight method
- [x] Print method not wrapping text when length would extend past the end of the screen (Issue #34)
- [ ] Print method not prefixing non-negative numbers with space character (Issue #41)
- [x] Parsing error when negative numbers are used in array definition with (x To y) format
- [x] Line with and height are off by 1 when using the B or BF option.
      This was preventing anything from being drawn when the height or width of the requested line was 0.
- [x] Name method not using correct syntax:
  - Expecting: NAME "oldFileName.txt", "newFileName.txt"
  - Should Be: NAME "oldFileName.txt" **AS** "newFileName.txt"

### Future - Unscheduled
#### Enhancements
* Add support for Static variable declarations
* Add support for Shared variable declarations in functions and subs
* Add support for _MapTriangle(3D)
* Add support for RANDOM file mode
  * Update Len function to return data type length for non-string variables
  * Add support for fixed length String variables
* Add support for Sound and Play
* Add support for View
* Add support for $Include
* Update InKey$ to fill key press buffer when key is held down
* Enable virtual keyboard for keyboard input on mobile (InKey$)
* Performance enhancements for array operations
* Allow QB64 keywords to be referenced with or without leading underscore ($NoPrefix)
* Add support for implicit variable declaration
* Performance enhancements for PSet cache when used in conjunction with line drawing methods
* Add Help tab to Console with Keyword reference

