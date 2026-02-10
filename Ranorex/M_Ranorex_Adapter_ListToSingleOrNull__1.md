# Adapter.ListToSingleOrNull(T) Method

> **Summary:** Returns the first item in the list or null if the list is empty.


| | AdapterListToSingleOrNullT Method |
|---|---|

 
> **Summary:** Returns the first item in the list or null if the list is empty.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected static T ListToSingleOrNull<T>(
	IList<T> list
)
where T : Adapter
Protected Shared Function ListToSingleOrNull(Of T As Adapter) ( 
	list As IList(Of T)
) As T
```

 
#### Parameters
 list Type: System.Collections.Generic IList T 
 A list of adapters. 
#### Type Parameters
 T The type of adapters in the list. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 The first item in the list or null if the list is empty. See Also 
#### Reference
 Adapter Class Ranorex Namespace