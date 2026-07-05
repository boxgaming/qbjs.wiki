Download a file from the virtual file system. 

## Syntax
**FS.DownloadFile** _filepath$_

## Parameters
* The _filepath$_ parameter indicates the file in the virtual filesystem which should be downloaded.

## Examples
_Example 1:_ Download a file from the virtual file system.
```qbasic
Import FS From "lib/io/fs.bas"

FS.DownloadFile "/test/img/logo.png"
```

## See Also
[FS.UploadFile](FS.UploadFile)   
[FS.ListDirectory](FS.ListDirectory)