# Adapter.FindChildren(T) Method

> **Summary:** Finds immediate child elements of the given capability adapter type.


| | AdapterFindChildrenT Method |
|---|---|

 
> **Summary:** Finds immediate child elements of the given capability adapter type.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic IList<T> FindChildren<T>()
where T : Adapter
Public Function FindChildren(Of T As Adapter) As IList(Of T)
```

 
#### Type Parameters
 T The adapter type to use. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: IList T 
 A list of matching element adapters. 
#### Implements
 IAdapter FindChildren T 
 See Also 
#### Reference
 Adapter Class FindChildren Overload Ranorex Namespace