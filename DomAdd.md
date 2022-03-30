Adds an existing html element to a new parent element.

## Syntax
**DomAdd** _element_ _[, parent]_ _[, insertBefore]_

## Parameters
* The element parameter indicates which element should be added.  
  It can be either the object returned from a previous DomCreate method or DomGet method or the String id of the element.
* The option _parent_ parameter can be either the object returned from a previous [[DomCreate]] method or [[DomGet]] method or the String id of the parent element.  The created element will be appended to the end of the current contents of the parent element (unless the _insertBefore_ parameter is specified).  If not specified the element will be added to the default container element.
* The optional _insertBefore_ parameter can be either the object returned from a previous [[DomCreate]] or [[DomGet]] method or the String id of a sibling html element.  The newly created element will be inserted into the specified _parent_ container element immediately before the indicated _insertBefore_ element.

## See Also
[[DomContainer]]
[[DomCreate]]
[[DomEvent]]
[[DomGet]]
[[DomGetImage]]
[[DomRemove]]