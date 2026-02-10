# FlavorElement.GetChildLineageFromPoint Method

> **Summary:** Returns a list of flavor elements that is the lineage to the flavor element at the specified screen location.


| | FlavorElementGetChildLineageFromPoint Method |
|---|---|

 
> **Summary:** Returns a list of flavor elements that is the lineage to the flavor element at the specified screen location.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract LinkedList<FlavorElement> GetChildLineageFromPoint(
	Point screenLocation,
	out FindRefineMode refineMode
)Public MustOverride Function GetChildLineageFromPoint ( 
	screenLocation As Point,
	<OutAttribute> ByRef refineMode As FindRefineMode
) As LinkedList(Of FlavorElement)
```

 
#### Parameters
 screenLocation Type: System.Drawing Point 
 The screen location to search at. refineMode Type: Ranorex.Core FindRefineMode 
 Can be set to indicate that further searching is required. 
#### Return Value
 Type: LinkedList FlavorElement 
 The lineage to the flavor element at the specified point as a list. Remarks The first element in the returned list is the direct child of this flavor element, the k-th element is the parent of the (k+1)-th element, and the last element is the actual flavor element at the specified screen location. Consequently, an empty list is to be returned if this element is the best fitting element at the requested point. 
Returns null if the specified screenLocation is not within this or one of its descendant elements.
 See Also 
#### Reference
 FlavorElement Class Ranorex.Core Namespace