# Adapter.FindDescendant(T) Method

> **Summary:** Finds a descendant of the given capability adapter type.


| | AdapterFindDescendantT Method |
|---|---|

 
> **Summary:** Finds a descendant of the given capability adapter type.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic T FindDescendant<T>()
where T : Adapter
Public Function FindDescendant(Of T As Adapter) As T
```

 
#### Type Parameters
 T The adapter type to use. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 The matching element adapter. 
#### Implements
 IAdapter FindDescendant T 
 Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no element is found. |

 See Also 
#### Reference
 Adapter Class FindDescendant Overload Ranorex Namespace