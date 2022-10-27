Future updates for planned releases will be maintained here as the project progresses.  

_Note: Items with strikethrough text indicate that the fix/enhancement has been pushed to the [QBJS-Dev](https://boxgm.itch.io/qbjs-dev) server._

### 0.6.0-beta
#### Fixes
* ~Update Input and Line Input to convert returned values to appropriate type~
* ~Line statement errors when no color parameter is specified but the subsequent B/BF parameter is~
* ~Fully support variable type suffixes in function/sub parameters.~
* ~Fix Line Input error~

#### Enhancements
* ~Add support for virtual filesystem to support File I/O methods (APPEND, BINARY, INPUT, OUTPUT)~
* ~Add support for loading and saving a project from a zip file containing the main source and dependencies stored in the virtual file system~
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
  * ~Input (file statement)~
  * ~Kill~
  * ~Line Input (file statement)~ 
  * ~LOF~
  * ~MkDir~ 
  * ~Open~
  * ~Print (file statement)~
  * ~Put~
  * ~Name~
  * ~RmDir~
  * ~Seek~
  * ~Write~
  * ~Write (file statement)~
  * ~XOR (bitwise)~

### Future - Unscheduled
#### Enhancements
* Add support for RANDOM file mode
* Update Len function to return data type length for non-string variables
* Add support for fixed length String variables
* Add support for _MapTriangle
* Add support for custom fonts
* Add support for Sound and Play
* Add support for View
* Add support for $Include
* Update InKey$ to fill key press buffer when key is held down
* Enable virtual keyboard for keyboard input on mobile (InKey$)
* Performance enhancements for array operations
* Allow QB64 keywords to be referenced with or without leading underscore ($NoPrefix)
* Add support for implicit variable declaration
* Add support for static variables

