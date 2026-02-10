# ElementSnapshot.Capture Method (Element, Boolean)

> **Summary:** Creates a new snapshot from a given (live) element instance.


| | ElementSnapshotCapture Method (Element, Boolean) |
|---|---|

 
> **Summary:** Creates a new snapshot from a given (live) element instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ElementSnapshot Capture(
	Element element,
	bool includeImage
)Public Shared Function Capture ( 
	element As Element,
	includeImage As Boolean
) As ElementSnapshot
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to be snapshotted. includeImage Type: System Boolean 
 Defines if a screenshot of the element should be included in the snapshot. 
#### Return Value
 Type: ElementSnapshot 
 A snapshot of the element tree. Remarks Depending on the configuration setting CompleteAncestorSnapshot , the snapshot will include the complete subtree of all ancestor elements. See Also 
#### Reference
 ElementSnapshot Class Capture Overload Ranorex.Core Namespace