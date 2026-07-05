Returns the filename portion of a file path.  
_Available in release 0.11.0_

## Syntax
_filename$_ = **FS.GetFilename** (_filepath$_)  

## Parameters
* The _filepath$_ parameter can be a full or relative file path.

## Examples
_Example:_ Print the filename portion of a relative file path.
```qbasic
Import FS From "lib/io/fs.bas"

Dim filepath As String
filepath = "./tools/test/parser.bas"

Dim filename As String
filename = FS.GetFilename(filepath)

Print filename
```
### Output
```
parser.bas
```
## See Also
[FS.GetParentPath](FS.GetParentPath)