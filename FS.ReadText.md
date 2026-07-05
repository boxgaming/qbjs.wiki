Returns the full contents of a text file as a string.  
_Available in release 0.11.0_

## Syntax
_fileContent$_ = **FS.ReadText** (_filepath$_)  

## Parameters
* The _filepath$_ parameter indicates the path to the file whose contents should be read.

## Examples
_Example:_ Print the full contents of a given file.
```qbasic
Import FS From "lib/io/fs.bas"

Dim content As String
content = FS.ReadText("README.txt")

Print content
```

## See Also
[FS.WriteFile](FS.WriteFile)