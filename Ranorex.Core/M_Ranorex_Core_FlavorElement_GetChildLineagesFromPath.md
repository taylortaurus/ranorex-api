# FlavorElement.GetChildLineagesFromPath Method

> **Summary:** Gets the child lineages from the current element to the elements with the given RxPath.


| | FlavorElementGetChildLineagesFromPath Method |
|---|---|

 
> **Summary:** Gets the child lineages from the current element to the elements with the given RxPath.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual IList<LinkedList<FlavorElement>> GetChildLineagesFromPath(
	RxPath path,
	int startIndex,
	bool findSingle,
	out int consumedSteps
)Public Overridable Function GetChildLineagesFromPath ( 
	path As RxPath,
	startIndex As Integer,
	findSingle As Boolean,
	<OutAttribute> ByRef consumedSteps As Integer
) As IList(Of LinkedList(Of FlavorElement))
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The relative RxPath to search for. startIndex Type: System Int32 
 The index to start searching from in the supplied RxPath. findSingle Type: System Boolean 
 Indicates whether the search should complete after matching one element. consumedSteps Type: System Int32 
 The number of steps consumed in the RxPath by the search operation. 
#### Return Value
 Type: IList LinkedList FlavorElement 
 Lineages of elements or an empty list if nothing was found, or null if the operation failed for some reason. Remarks Implementations are allowed to not process the whole path by specifying a consumedSteps length shorter than the complete path suffix length (from startIndex). See Also 
#### Reference
 FlavorElement Class Ranorex.Core Namespace