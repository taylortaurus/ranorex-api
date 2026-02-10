# ElementInfo.Create Method (Element, Element, RxPath, String, Boolean, Boolean, String, Boolean)

> **Summary:** Creates a new element info given an element and a path.


| | ElementInfoCreate Method (Element, Element, RxPath, String, Boolean, Boolean, String, Boolean) |
|---|---|

 
> **Summary:** Creates a new element info given an element and a path.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ElementInfo Create(
	Element target,
	Element rootElement,
	RxPath path,
	string refPath,
	bool captureImage,
	bool captureLineage,
	string sourceName,
	bool includeDynamicAttributeValues
)Public Shared Function Create ( 
	target As Element,
	rootElement As Element,
	path As RxPath,
	refPath As String,
	captureImage As Boolean,
	captureLineage As Boolean,
	sourceName As String,
	includeDynamicAttributeValues As Boolean
) As ElementInfo
```

 
#### Parameters
 target Type: Ranorex.Core Element 
 The target element to create the info from. rootElement Type: Ranorex.Core Element 
 The root element to create an additonal relative path to the target. path Type: Ranorex.Core RxPath 
 The already constructed element path. refPath Type: System String 
 The reference path for the element. Can be null. captureImage Type: System Boolean 
 Specifies whether to capture a screenshot for the element. captureLineage Type: System Boolean 
 if set to true also capture all parents. sourceName Type: System String 
 An arbitrary source name. includeDynamicAttributeValues Type: System Boolean 
 Specifies whether to include values from dynamic attributes in the Element snapshot. 
#### Return Value
 Type: ElementInfo 
 The created ElementInfo. See Also 
#### Reference
 ElementInfo Class Create Overload Ranorex.Core Namespace