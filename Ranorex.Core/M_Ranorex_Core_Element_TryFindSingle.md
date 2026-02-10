# Element.TryFindSingle Method (RxPath, Element)

> **Summary:** Tries to apply a Ranorex Path to the element.


| | ElementTryFindSingle Method (RxPath, Element) |
|---|---|

 
> **Summary:** Tries to apply a Ranorex Path to the element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool TryFindSingle(
	RxPath path,
	out Element foundElement
)Public Function TryFindSingle ( 
	path As RxPath,
	<OutAttribute> ByRef foundElement As Element
) As Boolean
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. foundElement Type: Ranorex.Core Element 
 The first element found or null if no element is found. 
#### Return Value
 Type: Boolean 
 True if an element is found for the specified path , otherwise false . 
#### Implements
 IElement TryFindSingle(RxPath, Element ) 
 See Also 
#### Reference
 Element Class TryFindSingle Overload Ranorex.Core Namespace