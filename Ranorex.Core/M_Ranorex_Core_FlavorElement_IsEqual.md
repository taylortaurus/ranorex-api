# FlavorElement.IsEqual Method

> **Summary:** Compares to flavor elements. This should be implemented using the best comparison method available.


| | FlavorElementIsEqual Method |
|---|---|

 
> **Summary:** Compares to flavor elements. This should be implemented using the best comparison method available.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual bool IsEqual(
	FlavorElement flavorElem
)Public Overridable Function IsEqual ( 
	flavorElem As FlavorElement
) As Boolean
```

 
#### Parameters
 flavorElem Type: Ranorex.Core FlavorElement 
 The flavor element to compare to. 
#### Return Value
 Type: Boolean 
 True if the flavor elements are equal. Remarks The base method compares the token values returned by GetRuntimeTokenValues . See Also 
#### Reference
 FlavorElement Class Ranorex.Core Namespace