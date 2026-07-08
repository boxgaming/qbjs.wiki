Inserts items(s) into an array at a specified index location.  
_Available in release 0.11.0_

## Syntax
**JSArray.Insert** _a_, _index%_, _item1_ [, _item2_, ... _itemN_]

## Parameters
* The _a_ parameter contains the native JavaScript array on which the operation will be performed.
* The _index%_ parameter indicates the zero-based index at which to start changing the array.
* One or more _item_ parameters can be passed to the method.  Items will be inserted into the array in the order they appear in the list.

## Example
```qbasic
Import JSArray From "lib/lang/array.bas"

Dim months As Object
months = JSArray.Create("Jan", "Mar", "Apr", "Jul")

JSArray.Insert months, 1, "Feb"
Print JSArray.Join(months)

JSArray.Insert months, 4, "May", "Jun"
Print JSArray.Join(months)
```
### Output
```
Jan,Feb,Mar,Apr,Jul
Jan,Feb,Mar,Apr,May,Jun,Jul
```

## See Also
[JSArray.Add](JSArray.Add)  
[JSArray.Create](JSArray.Create)  
[JSArray.Splice](JSArray.Splice)  
[JSArray.Join](JSArray.Join)  