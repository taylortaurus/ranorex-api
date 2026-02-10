# IElement.As(T) Method

> **Summary:** Returns an adapter of the specified type for the element.


| | IElementAsT Method |
|---|---|

 
> **Summary:** Returns an adapter of the specified type for the element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyT As<T>()
where T : Adapter
Function As(Of T As Adapter) As T
```

 
#### Type Parameters
 T The adapter type. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 The specified adapter for the element or null if the element does not provide the capabilities required for the adapter. See Also 
#### Reference
 IElement Interface Ranorex.Core Namespace