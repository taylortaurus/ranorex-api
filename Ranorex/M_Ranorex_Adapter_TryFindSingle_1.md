# Adapter.TryFindSingle Method (RxPath, Duration, Element)

> **Summary:** Tries to apply a Ranorex Path to the adapter, returning an Element.


| | AdapterTryFindSingle Method (RxPath, Duration, Element) |
|---|---|

 
> **Summary:** Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool TryFindSingle(
	RxPath path,
	Duration timeout,
	out Element foundElement
)Public Function TryFindSingle ( 
	path As RxPath,
	timeout As Duration,
	<OutAttribute> ByRef foundElement As Element
) As Boolean
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. timeout Type: Ranorex Duration 
 The time to keep looking for the element. foundElement Type: Ranorex.Core Element 
 The first element found or null if no element is found within the timeout. 
#### Return Value
 Type: Boolean 
 True if an element is found for the specified path within the specified timeout, otherwise false . 
#### Implements
 IAdapter TryFindSingle(RxPath, Duration, Element ) 
 See Also 
#### Reference
 Adapter Class TryFindSingle Overload Ranorex Namespace