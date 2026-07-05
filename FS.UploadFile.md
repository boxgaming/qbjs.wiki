Upload a file to the virtual file system. 

## Syntax
**FS.UploadFile** _destPath$_[, _filter$_][, _callbackMethod_]

## Parameters
* The _destPath$_ parameter indicates the directory in the virtual filesystem to which the uploaded file should be saved.
* The optional _filter$_ parameter specifies the file types which should be allowed for upload.  This is a comma separated list of file extensions and or content types.  If not specified, all file types are allowed.
* The optional _callbackMethod_ defines the sub or function which should be called on completion of the file upload.

## Examples
_Example 1:_ Upload a file to the current directory. Only allow image files and PDFs.
```qbasic
Import FS From "lib/io/fs.bas"

Print "Starting upload..."
FS.UploadFile , ".pdf, image/*", sub_OnUpload

Sub OnUpload (fullpath As String)
    Print "File upload complete: "; fullpath
End Sub
```

## See Also
[FS.DownloadFile](FS.DownloadFile)   
[FS.ListDirectory](FS.ListDirectory)