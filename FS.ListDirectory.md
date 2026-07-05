Lists the contents of a directory in the virtual file system. 

The returned array contains file descriptor items.  Each item has the following properties:
* name - the name of the file system object
* type - the type of the file system object (FILE or DIRECTORY)

## Syntax
_contents_ = **FS.ListDirectory** (_dirPath$_[, _listMode&_])  

## Parameters
* The _dirpath$_ parameter indicates the path to the directory whose contents should be listed. If not specified, this value will default to the current directory.
* The optional _listMode&_ parameter indicates whether to include file content, subdirectories or both.  If not specified, this value will default to ALL

## Examples
_Example 1:_ Display the contents of the current directory.
```qbasic
Import FS From "lib/io/fs.bas"

ReDim contents(0) As String
contents = FS.ListDirectory

Dim i As Integer
For i = 1 To UBound(contents)
    Print i; ": "; contents(i).name;
    If contents(i).type = FS.DIRECTORY Then
        Print, " DIR";
    End If
    Print
Next i
```
_Example 2:_ Display the file contents of the specified directory.
```qbasic
Import FS From "lib/io/fs.bas"

ReDim contents(0) As String
contents = FS.ListDirectory("/test/img", FS.FILE)

Dim i As Integer
For i = 1 To UBound(contents)
    Print i; ": "; contents(i).name
Next i
```

## See Also
[FS.UploadFile](FS.UploadFile)   
[FS.DownloadFile](FS.DownloadFile)