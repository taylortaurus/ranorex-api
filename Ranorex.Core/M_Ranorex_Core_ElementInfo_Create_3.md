# ElementInfo.Create Method (Element, Boolean, Boolean, String)

> **Summary:** Creates a new element info from a given element.


| | ElementInfoCreate Method (Element, Boolean, Boolean, String) |
|---|---|

 
> **Summary:** Creates a new element info from a given element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ElementInfo Create(
	Element target,
	bool captureImage,
	bool captureLineage,
	string sourceName
)Public Shared Function Create ( 
	target As Element,
	captureImage As Boolean,
	captureLineage As Boolean,
	sourceName As String
) As ElementInfo
```

 
#### Parameters
 target Type: Ranorex.Core Element 
 The target element to create the info from. captureImage Type: System Boolean 
 Set to true if an image should be captured. captureLineage Type: System Boolean 
 if set to true also capture all parents. sourceName Type: System String 
 An arbitrary source name. 
#### Return Value
 Type: ElementInfo 
 The created ElementInfo. See Also 
#### Reference
 ElementInfo Class Create Overload Ranorex.Core Namespace