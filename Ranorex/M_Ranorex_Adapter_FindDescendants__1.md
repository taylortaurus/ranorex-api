# Adapter.FindDescendants(T) Method

> **Summary:** Finds all descendants of the given capability adapter type.


| | AdapterFindDescendantsT Method |
|---|---|

 
> **Summary:** Finds all descendants of the given capability adapter type.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic IList<T> FindDescendants<T>()
where T : Adapter
Public Function FindDescendants(Of T As Adapter) As IList(Of T)
```

 
#### Type Parameters
 T The adapter type to use. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: IList T 
 A list of matching element adapters. 
#### Implements
 IAdapter FindDescendants T 
 See Also 
#### Reference
 Adapter Class FindDescendants Overload Ranorex Namespace