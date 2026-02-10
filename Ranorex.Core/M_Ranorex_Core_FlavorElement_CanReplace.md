# FlavorElement.CanReplace Method

> **Summary:** Returns a value specifying if this flavor element can replace elem.


| | FlavorElementCanReplace Method |
|---|---|

 
> **Summary:** Returns a value specifying if this flavor element can replace elem .
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual bool CanReplace(
	FlavorElement elem
)Public Overridable Function CanReplace ( 
	elem As FlavorElement
) As Boolean
```

 
#### Parameters
 elem Type: Ranorex.Core FlavorElement 
 The element to replace. 
#### Return Value
 Type: Boolean 
 True if this flavor element can replace elem , otherwise false . Remarks The base method returns true if this flavor element IsEqual(FlavorElement) to elem . See Also 
#### Reference
 FlavorElement Class Ranorex.Core Namespace