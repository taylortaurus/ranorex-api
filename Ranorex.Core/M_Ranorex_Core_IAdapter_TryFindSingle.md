# IAdapter.TryFindSingle Method (RxPath, Element)

> **Summary:** Tries to apply a Ranorex Path to the adapter, returning an Element.


| | IAdapterTryFindSingle Method (RxPath, Element) |
|---|---|

 
> **Summary:** Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md).
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopybool TryFindSingle(
	RxPath path,
	out Element foundElement
)Function TryFindSingle ( 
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
 True if an element is found for the specified path , otherwise false . See Also 
#### Reference
 IAdapter Interface TryFindSingle Overload Ranorex.Core Namespace