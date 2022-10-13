Future updates for planned releases will be maintained here as the project progresses.  

_Note: Items with strikethrough text indicate that the fix/enhancement has been pushed to the [QBJS-Dev](https://boxgm.itch.io/qbjs-dev) server._

### 0.6.0-beta
#### Fixes
* Update InKey$ to fill key press buffer when key is held down
* Update Input and Line Input to convert returned values to appropriate type
* Update Len function to return data type length for non-string variables
* ~Fix Line Input error~

#### Enhancements
* ~Add support for virtual filesystem to support File I/O methods~
* Add support for additional QBasic/QB64 Keywords
  * ~_CWD$~
  * ~_DirExists~
  * ~_FileExists~
  * ~_OS$~
  * ~_StartDir~
  * ~ChDir~ 
  * ~Close~
  * ~EOF~
  * ~Files~
  * ~FreeFile~
  * ~Get~
  * Input (file statement)
  * ~Kill~
  * ~Line Input (file statement)~ 
  * ~LOF~
  * ~MkDir~ 
  * ~Open~
  * ~Print (file statement)~
  * ~Put~
  * ~Name~
  * ~RmDir~
  * Seek
  * Write
  * Write (file statement)
  * XOR (bitwise)

### Future - Unscheduled
#### Enhancements
* Add support for _MapTriangle
* Add support for custom fonts
* Add support for Sound and Play
* Add support for View
* Enable virtual keyboard for keyboard input on mobile (InKey$)
* Performance enhancements for array operations
* Allow QB64 keywords to be referenced with or without leading underscore ($NoPrefix)
* Add support for implicit variable declaration

