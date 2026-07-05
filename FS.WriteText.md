Writes a string of text to a given file.  
_Available in release 0.11.0_

## Syntax
**FS.WriteText** _filename$_, _text$_  

## Parameters
* The _filename$_ parameter indicates the path to the file whose contents should be written.  If the file does not exist it will be created.
* The _text$_ parameter indicates the text content to write to the file.

## Examples
_Example:_ Write a string of text to a specified file.
```qbasic
Import FS From "lib/io/fs.bas"

Dim content As String
content = "This is the file content."

FS.WriteText "test.txt", content
```

## See Also
[FS.ReadText](FS.ReadText)