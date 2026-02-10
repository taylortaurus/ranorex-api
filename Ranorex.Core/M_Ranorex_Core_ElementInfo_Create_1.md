# ElementInfo.Create Method (Element, RxPath, String, Boolean, Boolean, String)

> **Summary:** Creates a new element info given an element and a path.


| | ElementInfoCreate Method (Element, RxPath, String, Boolean, Boolean, String) |
|---|---|

 
> **Summary:** Creates a new element info given an element and a path.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ElementInfo Create(
	Element target,
	RxPath path,
	string refPath,
	bool captureImage,
	bool captureLineage,
	string sourceName
)Public Shared Function Create ( 
	target As Element,
	path As RxPath,
	refPath As String,
	captureImage As Boolean,
	captureLineage As Boolean,
	sourceName As String
) As ElementInfo
```

 
#### Parameters
 target Type: Ranorex.Core Element 
 The target element to create the info from. path Type: Ranorex.Core RxPath 
 The already constructed element path. refPath Type: System String 
 The reference path for the element. Can be null. captureImage Type: System Boolean 
 Specifies whether to capture a screenshot for the element. captureLineage Type: System Boolean 
 if set to true also capture all parents. sourceName Type: System String 
 An arbitrary source name. 
#### Return Value
 Type: ElementInfo 
 The created ElementInfo. See Also 
#### Reference
 ElementInfo Class Create Overload Ranorex.Core Namespace