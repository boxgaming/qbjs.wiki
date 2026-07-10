Sets the value of an object's property by name.  
This method allows for setting object properties which contain reserved characters (e.g. " ").  
_Available in release 0.11.0_

## Syntax
**Obj.SetProperty** _o_, _pname_, _pvalue_

## Parameters
* The _o_ parameter contains the object on which the operation will be applied.
* The _pname_ parameter specifies the name of the property which will be set.
* The _pvalue_ parameter specifies the value to set.

## Examples
### _Example 1_: Set values on an object
```qbasic
Import Obj From "lib/lang/object.bas"

Dim As Object person
person.age = 30

Obj.SetProperty person, "age", 42
Obj.SetProperty person, "first name", "Billy"
Obj.SetProperty person, "last name", "Jones"

Print Obj.GetProperty(person, "age")
Print person.age
Print Obj.GetProperty(person, "first name")
Print Obj.GetProperty(person, "last name")
```
### Output
```
 42
 42
Billy
Jones
```

## See Also
[Obj.GetProperty](Obj.GetProperty)  
[Obj.Keys](Obj.Keys)  
[Obj.RemoveProperty](Obj.RemoveProperty)  
[JavaScript - Object.assign()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)