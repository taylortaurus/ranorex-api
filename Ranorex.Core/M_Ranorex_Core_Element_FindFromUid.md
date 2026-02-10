# Element.FindFromUid Method

> **Summary:** Finds a descendant element by its unique identifier attribute (defined by the owner flavor UidAttribute name).


| | ElementFindFromUid Method |
|---|---|

 
> **Summary:** Finds a descendant element by its unique identifier attribute (defined by the owner flavor UidAttribute name).
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool FindFromUid(
	string uidValue,
	out Element result
)Public Function FindFromUid ( 
	uidValue As String,
	<OutAttribute> ByRef result As Element
) As Boolean
```

 
#### Parameters
 uidValue Type: System String 
 The unique id value. result Type: Ranorex.Core Element 
 The result element, if anything was found. 
#### Return Value
 Type: Boolean 
 Returns true if an element was found for the given unique id value. 
#### Implements
 IElement FindFromUid(String, Element ) 
 Remarks For this to work, the underlying flavor element has to implement GetChildLineageFromUid() and has to set IsUidDomainRoot properly. See Also 
#### Reference
 Element Class Ranorex.Core Namespace