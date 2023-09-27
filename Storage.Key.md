Returns the key from browser storage identified by the key's index.

The total number of keys stored in browser storage can be retrieved with the [Storage.Length](Storage.Length) function.

## Syntax
_key$_ = **Storage.Key** (_index%_ _[, storageType]_)  

## Parameters
* The _index%_ parameter is the 0-based index of the storage key.
* The optional _storageType_ parameter indicates the type of storage.  Default is LOCAL if not specified.
  * LOCAL - Local browser storage. Values stored at this level will be persisted in the browser's local storage between sessions.
  * SESSION - Session browser storage.  Values stored at this level will only be persisted for the duration of the page session.

## See Also
[Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)  
[Window.sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage)  
[Storage.Set](Storage.Set)
[Storage.Clear](Storage.Clear)
[Storage.Key](Storage.Key)
[Storage.Length](Storage.Length)
[Storage.Remove](Storage.Remove)