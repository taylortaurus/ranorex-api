# Adapter.Filter(T) Method

> **Summary:** Filters the given element list by the specified adapter type. The returned adapter list correspond to the elements that could be converted to the specified adapter type.


| | AdapterFilterT Method |
|---|---|

 
> **Summary:** Filters the given element list by the specified adapter type. The returned adapter list correspond to the elements that could be converted to the specified adapter type.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic IList<T> Filter<T>(
	IList<Element> elements
)
where T : Adapter
Public Function Filter(Of T As Adapter) ( 
	elements As IList(Of Element)
) As IList(Of T)
```

 
#### Parameters
 elements Type: System.Collections.Generic IList Element 
 A list of elements. 
#### Type Parameters
 T The type of adapter to filter by. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: IList T 
 A list of adapter instances corresponding to the elements that could be converted to the specified adapter. 
#### Implements
 IAdapter Filter T (IList Element ) 
 See Also 
#### Reference
 Adapter Class Ranorex Namespace