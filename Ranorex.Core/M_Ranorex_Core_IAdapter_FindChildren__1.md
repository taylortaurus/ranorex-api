# IAdapter.FindChildren(T) Method

> **Summary:** Finds immediate child elements of the given capability adapter type.


| | IAdapterFindChildrenT Method |
|---|---|

 
> **Summary:** Finds immediate child elements of the given capability adapter type.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyIList<T> FindChildren<T>()
where T : Adapter
Function FindChildren(Of T As Adapter) As IList(Of T)
```

 
#### Type Parameters
 T The adapter type to use. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: IList T 
 A list of matching element adapters. See Also 
#### Reference
 IAdapter Interface FindChildren Overload Ranorex.Core Namespace