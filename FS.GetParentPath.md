Returns the parent directory portion of a file path.  
_Available in release 0.11.0_

## Syntax
_parentPath$_ = **FS.GetParentPath** (_filepath$_)  

## Parameters
* The _filepath$_ parameter can be a full or relative file path.

## Examples
_Example:_ Print the parent path portion of a full file path.
```qbasic
Import FS From "lib/io/fs.bas"

Dim filepath As String
filepath = "/util/tools/test/parser.bas"

Dim parentPath As String
parentpath = FS.GetParentPath(filepath)

Print parentPath
```
### Output
```
/utils/tools/test
```
## See Also
[FS.GetFilename](FS.GetFilename)