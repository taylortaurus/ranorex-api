# ElementSnapshot.CreateSimpleClone Method (Element, Int32, Boolean)

> **Summary:** Creates a simple clone snapshot of the element.


| | ElementSnapshotCreateSimpleClone Method (Element, Int32, Boolean) |
|---|---|

 
> **Summary:** Creates a simple clone snapshot of the element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Element CreateSimpleClone(
	Element element,
	int depth,
	bool includeDynamicAttributes
)Public Shared Function CreateSimpleClone ( 
	element As Element,
	depth As Integer,
	includeDynamicAttributes As Boolean
) As Element
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to use for the snapshot. depth Type: System Int32 
 The tree depth for the snapshot. (0=element itself). includeDynamicAttributes Type: System Boolean 
 Determines whether dynamic attributes are captured. 
#### Return Value
 Type: Element 
 The cloned element. See Also 
#### Reference
 ElementSnapshot Class CreateSimpleClone Overload Ranorex.Core Namespace