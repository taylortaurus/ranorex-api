# FlavorElement.GetChildLineageFromUid Method

> **Summary:** Gets the child lineage from the current element to the element with the given unique id.


| | FlavorElementGetChildLineageFromUid Method |
|---|---|

 
> **Summary:** Gets the child lineage from the current element to the element with the given unique id.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual LinkedList<FlavorElement> GetChildLineageFromUid(
	string uidValue,
	out UidFindResult result
)Public Overridable Function GetChildLineageFromUid ( 
	uidValue As String,
	<OutAttribute> ByRef result As UidFindResult
) As LinkedList(Of FlavorElement)
```

 
#### Parameters
 uidValue Type: System String 
 The uid value to search for. result Type: Ranorex.Core UidFindResult 
 The result status. This defaults to FindStatus.NotSupported if the flavor does not support unique id search. 
#### Return Value
 Type: LinkedList FlavorElement 
 A lineage of elements or null if nothing was found or the method is not supported. See Also 
#### Reference
 FlavorElement Class Ranorex.Core Namespace